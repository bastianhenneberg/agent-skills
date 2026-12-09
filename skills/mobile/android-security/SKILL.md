---
name: android-security
description: What Android's own security guidance leaves out for an app built on a Rust core — storing tokens with the Android Keystore (EncryptedSharedPreferences is deprecated), keeping secrets out of backups and device transfers, FLAG_SECURE and the recents screenshot, why the cleartext block and network security config don't cover Rust sockets, and TLS pinning in the core for self-signed pairing (fingerprint in the QR code, like Syncthing and KDE Connect) without the signature-skipping trap; plus which Google security skill covers intents, permissions and JNI, and what changes for a UniFFI core. Use when storing a token or key, pairing a device, opening a socket or TLS connection from the core, showing secret content on screen, or reviewing an Android app before release.
---

# Android security with a Rust core

Checked against **compileSdk 37, minSdk 29, UniFFI 0.33, rustls 0.23** (Dec 2026) unless a rule names another
version. Companion skills: `rust-mobile-core` (the core and its boundary), `android-app-setup` (project, gates, R8).

Marks: **Ours** = decided or measured while building our first app (09.12.2026) · **Source:** Android developer
documentation where a rule comes from it. Intents, permissions and JNI are covered by Google's skills — see §5.

## 1. Tokens and keys at rest

**Rule:** a secret (device token, session key, pairing secret) is encrypted with a key that lives in the
**Android Keystore**; only the ciphertext is stored.
- **EncryptedSharedPreferences / `androidx.security:security-crypto` is deprecated (Ours):** don't start with it.
  Generate a non-exportable AES-256-GCM key with `KeyGenParameterSpec` (`PURPOSE_ENCRYPT or PURPOSE_DECRYPT`,
  `BLOCK_MODE_GCM`, `ENCRYPTION_PADDING_NONE`) under a fixed alias, encrypt with a fresh IV per write, store
  `iv || ciphertext` in an app-private file or DataStore.
- Ask for StrongBox (`setIsStrongBoxBacked(true)`) where available and fall back on `StrongBoxUnavailableException`.
- A secret that must only be used while the person is there: `setUserAuthenticationRequired(true)` with a validity
  window, unlocked through `BiometricPrompt`.
- **Plan for the key being gone:** a factory reset, a restore onto another phone or a changed lock screen can
  invalidate the key (`KeyPermanentlyInvalidatedException`, `AEADBadTagException` on decrypt). Treat that as "not
  paired anymore" and offer to pair again — never crash, never retry in a loop.
- **Who stores:** the view stores and loads; the Rust core receives the secret in memory when it needs it and never
  writes it to disk itself. In Rust keep it in a `zeroize::Zeroizing` buffer and don't `Debug`-print it.
- No secret in source, `BuildConfig`, resources or the `.so`: all of them are readable from the APK. `strings` on
  the stripped `.so` shows every literal.

## 2. Backups and device transfer

**Symptom:** after moving to a new phone the app starts "paired" and fails every request — the ciphertext was copied,
the Keystore key was not (Keystore keys never leave the device).
**Rule (Ours):**
- `android:allowBackup="false"` in `<application>`.
- For apps targeting Android 12+ that flag no longer stops **device-to-device transfer**: add
  `android:dataExtractionRules="@xml/data_extraction_rules"` excluding the secret files (or everything) under both
  `<cloud-backup>` and `<device-transfer>`.
- Still handle the "ciphertext without key" case from §1 — some restore paths will always find a way.
- Pairing state belongs to the device: the other side should list paired phones and let the person revoke one.

## 3. Network: cleartext and TLS live in the core

### 3.1 Android's cleartext block doesn't see Rust sockets

**Ours:** `android:usesCleartextTraffic="false"` and `network_security_config.xml` (cleartext, pins, trust anchors)
are enforced by the **Java** network stack (`HttpURLConnection`, OkHttp and what uses them). A Rust core's
`TcpStream` — tokio, reqwest, hyper, tungstenite — goes straight to the socket and is not checked.
**Rule:** the core decides what it may connect to. Refuse plaintext except where the protocol says so explicitly
(and then document why), enforce TLS and pinning in Rust, and test it from Rust. Keep the manifest settings anyway
for any Java-stack traffic (WebView, libraries).

### 3.2 Pairing with a self-signed certificate: the fingerprint is in the QR

The model of Syncthing and KDE Connect (**Ours**, our design): the machine has its own self-signed certificate; the
QR code it shows carries host, port, a one-time pairing code **and the SHA-256 fingerprint of its certificate**.
The phone trusts exactly that certificate, and the QR (seen on the person's own screen) is the trust anchor.
- **No fingerprint, no connection.** A pairing link without one is refused; no silent "trust on first use"
  fallback — that hands the first connection to whoever answers on the network.
- Store the fingerprint with the pairing (§1) and pin it on every later connection. A changed certificate is a
  **stop** with a clear message ("the computer's identity changed — pair again"), never an automatic re-pin.
- Compare the fingerprint in constant time; normalise its text form (case, colons) once when reading the QR.
- The pairing code is one-time and short-lived on the other side; the phone never stores it.

### 3.3 The pinning verifier must still check the handshake signature

**Trap:** a custom rustls `ServerCertVerifier` compares the fingerprint in `verify_server_cert` and returns
`HandshakeSignatureValid::assertion()` from `verify_tls12_signature`/`verify_tls13_signature` "because the cert is
pinned". The certificate is public: an attacker on the network presents the **real** certificate with their own
key, and nothing checks that the server holds the private key. That is a full man-in-the-middle.
**Rule:**
```rust
impl ServerCertVerifier for PinnedCert {
    fn verify_server_cert(&self, end_entity: &CertificateDer<'_>, intermediates: &[CertificateDer<'_>],
                          _name: &ServerName<'_>, _ocsp: &[u8], _now: UnixTime)
        -> Result<ServerCertVerified, rustls::Error> {
        let seen = Sha256::digest(end_entity.as_ref());
        if intermediates.is_empty() && bool::from(seen.ct_eq(&self.fingerprint)) {
            Ok(ServerCertVerified::assertion())
        } else {
            Err(rustls::Error::InvalidCertificate(CertificateError::ApplicationVerificationFailure))
        }
    }
    // These two prove the server owns the pinned certificate's key. Never return assertion() here.
    fn verify_tls12_signature(&self, msg: &[u8], cert: &CertificateDer<'_>, dss: &DigitallySignedStruct)
        -> Result<HandshakeSignatureValid, rustls::Error> {
        rustls::crypto::verify_tls12_signature(msg, cert, dss, &self.algorithms)
    }
    fn verify_tls13_signature(&self, msg: &[u8], cert: &CertificateDer<'_>, dss: &DigitallySignedStruct)
        -> Result<HandshakeSignatureValid, rustls::Error> {
        rustls::crypto::verify_tls13_signature(msg, cert, dss, &self.algorithms)
    }
    fn supported_verify_schemes(&self) -> Vec<SignatureScheme> { self.algorithms.supported_schemes() }
}
// self.algorithms = provider.signature_verification_algorithms
```
- Prove it with two tests against a local server: the right cert passes; a server presenting the **same certificate
  with a different private key** (or a different cert) fails.
- Ignoring name and expiry is intentional for a pinned self-signed cert; say so in a comment.
- Prefer TLS 1.3 only when both sides are ours.

### 3.4 Public servers

For connections to servers with public certificates use normal verification — `webpki-roots` (bundled roots) or
`rustls-platform-verifier` (the system's roots; on Android it needs an init call with the JVM and its Kotlin part —
follow its README). Never ship a "danger: accept invalid certs" path, not even behind a debug flag a release build can
reach.

## 4. Screens that show secrets

- `window.setFlags(FLAG_SECURE, FLAG_SECURE)` (**Ours**) on screens that show a token, a pairing code or private
  content: it blocks screenshots, screen recording, casting to non-secure displays and the image in the recents
  overview. For an app whose main content is private (a terminal), set it for the whole Activity and offer a setting.
- On API 33+ also `setRecentsScreenshotEnabled(false)` if only the recents thumbnail matters.
- Clear secret fields when the screen goes to the background; don't keep a pairing code on screen after use.
- Text fields for secrets: `KeyboardType.Password` and no autocorrect, so the keyboard learns nothing.

## 5. Intents, permissions, JNI: load Google's skills

| Topic | Skill |
|---|---|
| Exported components, deep links, nested intents, PendingIntents, receivers | `android-intent-security` |
| Runtime permissions, custom permissions, securing Services/Receivers/Providers, caller checks | `android-permissions-security` |
| JNI boundary, native libraries, hardcoded keys in `.so`, path races | `android-jni-security` |

What changes with a UniFFI core (**Ours**):
- **A pairing deep link is parsed in the core**, not in Kotlin: the core's parser (`parse_pair_link`) refuses
  anything else and is unit-tested with the exact strings the other side prints. The Activity only hands the text
  over and shows a confirmation screen before acting.
- **Ask for the camera only to scan the QR**, at that moment, and always offer pasting the link as the alternative —
  a denied permission must not block pairing.
- **There is normally no hand-written JNI:** UniFFI goes through JNA and catches Rust panics at the boundary (they
  arrive as `InternalException`). `android-jni-security` applies fully as soon as you add any `extern "system"` /
  `external fun` yourself — e.g. the `JavaVM` init for attaching Rust threads (`rust-mobile-core` §2.5); wrap every
  such Rust body in `std::panic::catch_unwind`.
- **Files to the core:** for `content://` URIs and shared files open them in Kotlin
  (`ContentResolver.openFileDescriptor`) and pass the fd (`detachFd()` if the core takes ownership) instead of a path
  the app checked first. Paths inside `filesDir` the app created itself are fine.
- **Sizes:** the core caps what it accepts from the network and the app (frame sizes, string lengths) instead of
  trusting a length field.
- **Logs:** no tokens, pairing codes or terminal content in logcat — neither Kotlin `Log` nor Rust `android_logger`;
  release builds log at info at most.

## Review checklist

- [ ] Secrets encrypted with a non-exportable Keystore AES-GCM key; no EncryptedSharedPreferences; nothing secret in
      code, resources or the `.so`.
- [ ] Lost/invalid key handled as "pair again", no crash.
- [ ] `allowBackup="false"` and `dataExtractionRules` excluding secrets from cloud backup **and** device transfer.
- [ ] Cleartext/TLS rules enforced in the Rust core; manifest/network config kept for the Java stack.
- [ ] Pairing QR carries the certificate fingerprint; no TOFU fallback; changed certificate stops with a message.
- [ ] Pinning verifier checks the handshake signatures; tested with the right cert + wrong key.
- [ ] No accept-invalid-certs path reachable in release.
- [ ] `FLAG_SECURE` on secret/private screens; secret fields cleared in the background.
- [ ] Deep links parsed in the core and confirmed; camera optional (paste works).
- [ ] Any hand-written JNI reviewed with `android-jni-security`; Rust bodies under `catch_unwind`; fds, not checked
      paths.
- [ ] Components and permissions reviewed with `android-intent-security` and `android-permissions-security`.
- [ ] No secrets in logs.
