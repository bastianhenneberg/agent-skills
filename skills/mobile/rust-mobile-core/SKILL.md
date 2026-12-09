---
name: rust-mobile-core
description: Designing and building one Rust core for native Android (Kotlin/Compose) and Apple (SwiftUI) apps with UniFFI — what belongs in the core and what in the views, the FFI boundary (own records, one error enum per area, no serde or third-party types across, objects and their lifetimes, blocking vs async calls and which thread runs them, callbacks from Rust threads), building for Android (cargo-ndk, ABIs, own toolchain and target dir) and Apple (staticlib, XCFramework), generating bindings in library mode (and why a stripped release build has no metadata), keeping core, bindings and apps on one version, testing the core without a device, and CI. Use when starting or changing a shared Rust core for mobile apps, adding a function/record/object to a UniFFI API, wiring the core into Gradle or Xcode, or when a build, binding generation or first native call fails.
---

# Rust core for native apps (UniFFI)

Checked against **UniFFI 0.33.0**, Rust 1.100, AGP 9.5.3, NDK 28.2, compileSdk 37 (Dec 2026) unless a rule names another version.
Our decision: one Rust core, thin native views — Kotlin/Jetpack Compose on Android, SwiftUI on Apple. No shared
UI layer. Companion skills: `android-app-setup` (Android project, gates, R8), `android-security` (secrets, TLS).

Marks: **Source: UniFFI user guide** (mozilla.github.io/uniffi-rs) · **Ours** = measured while building our first
app's skeleton (09.12.2026), or read in the crate source where the guide is silent.

## 1. What goes into the core

**Rule:** the core owns everything that must behave the same on both platforms; a view owns only what the
platform draws or grants.

| Core (Rust) | View (Kotlin / Swift) |
|---|---|
| Protocol, wire formats, parsing of links/QR payloads | Layout, navigation, animation, strings shown to people |
| Network sockets, TLS and its pinning, reconnect/backoff | Asking for permissions, notifications, share sheets |
| State machines (pairing, session, sync), validation | Lifecycle: when to start/stop the core's work |
| Crypto that must match the server bit for bit | Secret **storage** (Keystore / Keychain) — the core asks, the view stores |
| Version and compatibility checks with the server | Accessibility, edge-to-edge, theming |

- Don't duplicate a rule in Kotlin and Swift "because it's small" — two implementations drift. If both apps need it,
  it is core.
- Security rules for sockets **must** live in the core (**Ours**): Android's cleartext block and the network
  security config apply to the Java network stack only; a Rust socket bypasses them. See `android-security` §3.
- Keep the core free of platform crates in its public API. `#[cfg(target_os = "android")]` inside is fine; an
  exported function that exists only on one platform is not.

## 2. Designing the boundary

### 2.1 Own types only — no serde, no third-party types across

**Symptom:** an exported function returns `serde_json::Value`, `url::Url` or a `chrono` type and the crate won't
compile, or the bindings get an opaque string nobody can use.
**Cause:** every type crossing the FFI must be a UniFFI type (**Source: UniFFI**, "Remote and External types"):
types of crates without UniFFI need a mirror definition with `#[uniffi::remote(...)]` or a custom type.
**Rule:**
- Define small `#[derive(uniffi::Record)]` structs and `#[derive(uniffi::Enum)]` enums for exactly what a screen
  needs. Map wire types (serde) to them inside the core. The wire format may change without touching the apps.
- Built-ins that map well (**Source: UniFFI**, built-in types): `String`, integers, `bool`, `Vec<T>`,
  `HashMap<K,V>`, `Option<T>`, `Vec<u8>` (→ `ByteArray`/`Data`), `SystemTime` and `Duration` (precision may be lost
  in Swift).
- A string the app must parse (JSON, "host:port") is a missing record. Parse in the core.
- Name types so they don't clash on the other side: a Rust `Result`, `Error`, `Color`, `Text`, `Shape`, `View`
  collides with Swift/SwiftUI or Kotlin standard names in the app that imports both. Prefer `PairLink`,
  `SessionError`.

### 2.2 One error enum per area, every fallible call returns `Result`

```rust
#[derive(Debug, Clone, PartialEq, Eq, thiserror::Error, uniffi::Error)]
pub enum PairLinkError {
    #[error("This is not an imkr pairing link.")]
    NotAPairLink,
    #[error("The pairing link has no code.")]
    MissingCode,
}

#[uniffi::export]
pub fn parse_pair_link(text: &str) -> Result<PairLink, PairLinkError> { /* … */ }
```
- Errors must be enums implementing `std::error::Error` (**Source: UniFFI**, "Throwing errors"); Kotlin gets an
  exception class per variant, Swift an `Error` enum and `throws`.
- Variant fields cross by default; `#[uniffi(flat_error)]` sends only the variant and its `Display` text — use it for
  wrapped library errors whose fields the app can't act on.
- **A panic is not an error value.** Kotlin turns it into `InternalException`; in Swift a panic inside a
  non-throwing function becomes a fatal, uncatchable error (**Source: UniFFI**, Swift bindings). So: anything that
  can fail returns `Result`, no `unwrap()` on input, and `panic = "abort"` is not an option for a library loaded by
  an app.
- One enum per area (pairing, connection, storage), not one global enum: the view's `when`/`switch` stays
  exhaustive and meaningful.

### 2.3 Records vs objects

- **Record** (`uniffi::Record`): plain data, copied across on each call. Use for results and screen state.
- **Object** (`uniffi::Object`): a live Rust struct behind an `Arc`, with methods (**Source: UniFFI**, Interfaces).
  Use for things with identity and resources: a connection, a session, a store.
- Objects are called from **any thread** on the foreign side, so they must be `Send + Sync`; a `RefCell` field
  won't compile — use `Mutex`/atomics (**Source: UniFFI**).
- **Kotlin objects must be closed.** Generated classes implement `AutoCloseable`; `close()` releases the Rust side,
  the cleaner is only a fallback (**Source: UniFFI**, Kotlin lifetimes). Hold long-lived objects in a ViewModel and
  `close()` them in `onCleared()`; short ones in `.use { }`. A record containing objects closes them with itself;
  a `List` of objects does not — close each.
- Every object gets a foreign interface for tests: Kotlin `FooInterface`, Swift `FooProtocol` (**Ours**, read in
  uniffi_bindgen 0.33 `object_interface_name`; Swift: **Source: UniFFI**). Views depend on the interface, tests pass
  a fake.
- For Compose, generate immutable records (`generate_immutable_records = true`, §5): `val` fields let the Compose
  compiler infer stability; `var` fields make every record unstable.

### 2.4 Blocking vs async, and which thread runs it

**A synchronous exported function blocks the thread that calls it.** Called from Android's main thread, a slow one
is an ANR (diagnose with the `anr-audit-and-fix` skill).

- **Sync** functions: fine for pure, fast work (parsing a link, validating input). Anything with I/O, locks held for
  long or crypto on large data: call it from `Dispatchers.IO` (Kotlin) / a `Task` off the main actor (Swift), or
  make it async.
- **Async** functions (`pub async fn`): Kotlin gets a `suspend fun`, Swift an `async` func. The **foreign side
  drives the future** — no Rust runtime is needed for plain futures (**Source: UniFFI**, Async/Future support).
- Futures that use tokio I/O need a tokio context: `#[uniffi::export(async_runtime = "tokio")]` with the `tokio`
  feature of `uniffi` (only `"tokio"` is accepted; **Ours**, read in uniffi_macros 0.33 source).
- **No cancellation across the FFI** (**Source: UniFFI**): cancelling the Kotlin coroutine does not stop the Rust
  future. Give long operations an explicit `cancel()` on their object (a flag or a `CancellationToken` the future
  checks) and map "cancelled" to an error variant.
- Kotlin async support needs `kotlinx-coroutines-core` ≥ 1.6 (**Source: UniFFI**).

### 2.5 Pushing events from Rust to the app

Prefer **pull**: the core keeps state, the view asks (`session.state()`), or awaits the next change
(`async fn next_event(&self) -> Event`) in a coroutine loop. It keeps threads on the app's side.

If you need a listener, export a trait the app implements (`#[uniffi::export(with_foreign)]`, a "foreign trait"):
- It must be `Send + Sync`; its methods should return `Result`, otherwise a failure on the foreign side panics in
  Rust (**Source: UniFFI**, Foreign traits).
- It is called on **the Rust thread that calls it**, never the main thread: post to a `MutableStateFlow` (thread
  safe) or `withContext(Dispatchers.Main)`; on Apple hop to the main actor.
- Rust threads that call into Kotlin often (a tokio pool): attach them to the JVM once
  (`on_thread_start` + `attach_current_thread_permanently`), otherwise JNA attaches and detaches on **every** call,
  which is heavy (**Source: UniFFI**, Gradle page).

## 3. Building for Android

### 3.1 Toolchain apart from the system Rust

**Symptom (Ours):** `rustup target add aarch64-linux-android` fails — Arch's packaged `rust` has no rustup and no
Android targets.
**Rule:** install a separate rustup with its own `RUSTUP_HOME`/`CARGO_HOME` (we use
`~/.local/share/android-tools/{rustup,cargo}`) and put its `bin` on `PATH` **only inside the build script**. Never
install it into `~/.cargo/bin`: that rustup's `cargo` shim would shadow the system cargo for every other project.
Same pattern for the JDK (`$TOOLS/jdk21`, see `android-app-setup` §2.1) and `ANDROID_NDK_HOME` (newest under
`$ANDROID_HOME/ndk/*`).

### 3.2 Own `CARGO_TARGET_DIR`

**Symptom (Ours):** every switch between `cargo build` for the desktop app and the Android build recompiles
everything. **Cause:** two different compilers (system rustc and the rustup one) write the same `target/`, and
each throws away the other's artifacts. **Rule:** the Android build uses `target/android`.

### 3.3 cargo-ndk and ABIs

```sh
export CARGO_TARGET_DIR="$root/target/android"
cargo ndk -t arm64-v8a -t x86_64 -o "$gen/jniLibs" build --release -p my-core
```
- `arm64-v8a` = phones, `x86_64` = emulator on a PC. Add `armeabi-v7a` only if you decide to support old 32-bit
  devices — then build the core for it too.
- **The app must declare the same list** in `ndk { abiFilters += listOf("arm64-v8a", "x86_64") }` (**Ours**):
  JNA ships `libjnidispatch.so` for every ABI (arm, mips, x86 …), so without the filter the APK installs on a 32-bit
  device and crashes at the first Rust call with "library not found".
- `crate-type = ["lib", "cdylib", "staticlib"]`: `cdylib` for Android (loaded by JNA), `staticlib` for Apple, `lib`
  for Rust tests and the bindgen binary.

## 4. Building for Apple

Not yet built by us: this section is the plan from UniFFI's documentation. Verify it on the first Apple build and
mark what you measured **Ours**. For the Swift/SwiftUI side itself use the installed skills: `swiftui-pro`,
`swiftui-expert-skill`, `swiftui-performance-audit`, `swift-concurrency`, `swift-concurrency-pro`, and
`xcode-project-setup` to add the Swift package to the Xcode project.

- **Targets:** `aarch64-apple-ios` (devices), `aarch64-apple-ios-sim` (Apple-silicon simulator), plus
  `aarch64-apple-darwin` if a macOS app comes. Every extra target is another full build; add `x86_64-apple-ios` only
  if someone still runs an Intel simulator.
- **Link the staticlib** (`.a`) into the app (`crate-type` includes `"staticlib"`, §3.3); UniFFI's Xcode page says
  to put it in "Link Binary with Libraries". iOS apps don't load loose dylibs.
- **Bindings:** a second bindgen binary in the core crate calling `uniffi::uniffi_bindgen_swift()` (**Source:
  UniFFI**, uniffi-bindgen-swift). It always runs in library mode on the `.a`, like §5:
  ```sh
  cargo run -p my-core --bin uniffi-bindgen-swift -- target/…/libmy_core.a out/swift --swift-sources
  cargo run -p my-core --bin uniffi-bindgen-swift -- target/…/libmy_core.a out/Headers --headers
  cargo run -p my-core --bin uniffi-bindgen-swift -- target/…/libmy_core.a out/Headers \
      --xcframework --modulemap --modulemap-filename module.modulemap
  ```
  It produces three kinds of files: the C header, a modulemap for the C FFI module, and the Swift API source that
  imports it (**Source: UniFFI**, Swift overview).
- **XCFramework:** one `.a` per platform (merge the simulator archs with `lipo` first), then
  `xcodebuild -create-xcframework -library <device.a> -headers out/Headers -library <sim.a> -headers out/Headers
  -output MyCore.xcframework`. The modulemap inside must be named **`module.modulemap`**, the name Clang and
  XCFrameworks expect (**Source: UniFFI**, Swift module page).
- **Swift package:** wrap it as a local package — a `.binaryTarget` pointing at the XCFramework and a regular target
  holding the generated `.swift` source that depends on it — so the app imports one module. Generated sources stay
  build output (§5).
- **Swift 6 / Sendable:** UniFFI's Swift support is partial — most generated code is `Sendable`, async code
  isn't yet; a foreign trait's generated protocol requires `Sendable`, so its implementation must be too (**Source:
  UniFFI**, Swift overview). Check strict-concurrency warnings with `swift-concurrency` before silencing them.
- **Panics:** in a non-throwing Swift function a Rust panic is a fatal, uncatchable error (§2.2) — another reason
  every fallible export returns `Result`.
- **Local loop:** build one debug slice for the simulator you run; the full release XCFramework is CI's job.

## 5. Generating bindings

```sh
# host debug build: it still has the metadata (see below)
cargo build -q -p my-core --lib
cargo run -q -p my-core --bin uniffi-bindgen -- generate \
    --library "$CARGO_TARGET_DIR/debug/libmy_core.so" \
    --language kotlin --out-dir "$gen/uniffi" --no-format
```
- **Library mode** (`--library`) reads the metadata the proc macros put into the built library; it is the
  recommended mode and needed for some external-type features (**Source: UniFFI**). Run it inside the cargo
  workspace.
- **A stripped release build has no metadata** (**Ours**): with `strip = true` in the release profile,
  `generate --library` on the release `.so` finds nothing. Generate from a host **debug** build of the same source;
  ship the stripped release `.so`.
- The bindgen binary lives in the core crate (`src/bin/uniffi-bindgen.rs` calling `uniffi::uniffi_bindgen_main()`,
  `uniffi` feature `cli`), so its version always equals the library's.
- `uniffi.toml` next to the core's `Cargo.toml`:
  ```toml
  [bindings.kotlin]
  package_name = "dev.example.core"   # default would be uniffi.<crate>
  generate_immutable_records = true   # val fields → stable for Compose
  android = true                      # Android-specific cleaner/optimisations
  ```
- Generated sources are build output, not source: don't commit them, regenerate on every build. With AGP 9 they go
  into `sourceSets["main"].kotlin`, not `java` (see `android-app-setup` §2.3).
- The `.so` goes into `jniLibs` via `sourceSets["main"].jniLibs.directories.add(...)`.

## 6. One version for core, bindings and apps

- The generated Kotlin checks per-function **checksums** when the library loads and throws
  `UniFFI API checksum mismatch` if bindings and `.so` come from different sources (**Ours**, generated code). So:
  bindings and library from the same build script run, never a cached `.so` with fresh bindings. Don't set
  `omit_checksums`.
- Export `core_version()` and show it in the app's about screen; it is the first question in every bug report.
- The core talks to a server that is updated separately: put a **protocol version** on the wire and refuse or
  degrade clearly on mismatch. App store rollouts mean old apps meet new servers for weeks.
- Version the core with the repo (same tag as the server when they ship together); bump the app's `versionCode`
  whenever the core changes.

## 7. Testing without a device

- Most logic is plain Rust: `cargo test -p my-core` on the host, no emulator. Keep the exported functions thin
  wrappers over testable internals.
- Test the parsing of what other programs produce (QR payloads, server messages) with the exact strings those
  programs print — copied from their tests, not retyped.
- ViewModel tests on the JVM use a fake of the generated `FooInterface`; they don't load the `.so`.
- One smoke test on an emulator per release: install, open, one call into the core. It catches ABI filters, JNA,
  R8 and checksum problems that no host test sees — measured: a minified build without the JNA keep rules builds
  fine and crashes at start (`android-app-setup` §4). Test setup for the app itself: the `testing-setup` skill.

## 8. CI

- A job for the core (`cargo fmt --check`, `clippy -D warnings`, `cargo test -p my-core`) runs with the rest of
  the workspace.
- A separate job builds the app only when `android/**`, `mobile/**` or `Cargo.lock` change (path filter).
- Pin the Rust toolchain version (`RUST_VERSION` env), add only the Android targets you ship, install `cargo-ndk`
  from a pinned action; JDK 21 via `actions/setup-java`. Pin actions by commit SHA.
- Upload the debug APK as an artifact so a reviewer can install it.
- Cache the Gradle and cargo directories (rustup toolchain + targets, `~/.cargo/registry`, the Android target dir).
- The app's quality gates (ktlint, detekt, Lint, minified release) run in the same workflow: `android-app-setup` §3.

## Review checklist

- [ ] Logic both apps need is in the core; views only draw, ask the OS and store secrets.
- [ ] Network rules (cleartext, TLS, pinning) enforced in the core.
- [ ] Only own records/enums/objects cross; no serde/third-party types, no JSON strings for the app to parse.
- [ ] No type named like a Swift/SwiftUI/Kotlin standard type.
- [ ] Every fallible export returns `Result<_, AreaError>`; no `unwrap` on input; no `panic = "abort"`.
- [ ] Objects `Send + Sync`; Kotlin closes them (`onCleared`, `.use`); lists of objects closed one by one.
- [ ] Slow sync calls run off the main thread; tokio futures use `async_runtime = "tokio"`; long operations have
      `cancel()`.
- [ ] Callbacks from Rust threads hop to the main thread; frequently-calling Rust threads attached to the JVM once.
- [ ] Android: own rustup/CARGO_HOME outside `~/.cargo/bin`, own `CARGO_TARGET_DIR`, cargo-ndk ABIs ==
      `abiFilters`.
- [ ] Bindings from a host debug build in library mode; release `.so` stripped; generated code not committed.
- [ ] `uniffi.toml` sets package name and immutable records.
- [ ] Bindings and library from the same build run; `core_version()` visible; protocol version on the wire.
- [ ] Core tested with `cargo test`; one emulator smoke test per release.
