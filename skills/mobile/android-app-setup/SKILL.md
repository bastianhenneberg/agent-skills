---
name: android-app-setup
description: Our verified traps and quality gates for the Android app of a Rust core (Kotlin, Jetpack Compose, UniFFI over JNA) — which installed Google skill to load for what and what it doesn't know about a Rust core, JDK 21 when the system Java is too new, Compose BOM vs compileSdk, AGP 9 built-in Kotlin and the generated bindings' source set, abiFilters, structure and state with the core (ViewModel, closing core objects, core errors), the gates (Kotlin allWarningsAsErrors, pinned ktlint, detekt unused-code rules without baseline, Android Lint warningsAsErrors with UnusedResources, tests with a counter-proof, minified release, in the build script and CI) including the detekt task that checks nothing, R8 with only the keep rules JNA/UniFFI need, and the emulator without KVM. Use when setting up or upgrading the Android project, wiring a screen to the core, adding or debugging the build, CI or code-quality gates, a crash that only happens in a release build, or before reaching for an Android topic another skill covers.
---

# Android app setup: traps, gates, skill map

Checked against **AGP 9.5.3, Gradle 9.9.3, Kotlin 2.5.0 (Compose plugin), Compose BOM 2026.09.00, compileSdk 37,
JDK 21, ktlint-gradle 15.0.0 / ktlint 2.0.0, detekt 2.0.0-alpha.7** (Dec 2026). Everything here was measured on our
app skeleton (09.12.2026) unless marked otherwise. The Rust core, its bindings and threads: `rust-mobile-core`.
Secrets, TLS: `android-security`.

Our standard for the Kotlin side: **clean, tidy, no dead code, working.** The gates in §4 enforce it; a warning is
fixed, not suppressed or baselined.

## 1. Which skill for what

These Google skills were reviewed and are available; load the one that fits instead of working from memory:

| Topic | Skill |
|---|---|
| `android` CLI: SDK packages, create/run/install, emulator, `layout`/`screen` UI inspection, docs search | `android-cli` |
| Upgrading to AGP 9, built-in Kotlin, new DSL | `agp-9-upgrade` |
| Screens, recomposition, lazy lists, jank | `jetpack-compose-performance` |
| Content under system bars, keyboard (IME) insets | `edge-to-edge` |
| Navigation, back stacks, deep links, list-detail scenes | `navigation-3` |
| Tablets, foldables, window sizes, keyboard/mouse | `adaptive` |
| Unit, Robolectric, screenshot and end-to-end test setup | `testing-setup` |
| Main-thread blocking, ANR traces | `anr-audit-and-fix` |
| Exported components, intents, PendingIntents | `android-intent-security` |
| Runtime permissions, custom permissions, IPC callers | `android-permissions-security` |
| Hand-written JNI / C++ | `android-jni-security` |

R8 for our app is §5 here (source: Google's guide "Enable app optimization with R8", developer.android.com/r8).

What those skills don't know about a Rust core (**Ours**):
- **ANR** (`anr-audit-and-fix`): every exported *sync* core function that touches network, disk or a lock is
  blocking I/O. Call it in `withContext(Dispatchers.IO)` — `viewModelScope` runs on Main — or make it `async` in the
  core (then it is a `suspend fun`).
- **Rust callback threads:** a foreign trait the core calls runs on a Rust thread. Write to a `MutableStateFlow`;
  never touch UI objects there.
- **Performance** (`jetpack-compose-performance`): records from the core are stable for Compose only with
  `generate_immutable_records = true` (`rust-mobile-core` §5). A terminal-like view draws in one `Canvas` reading
  its state in the draw phase, not in thousands of `Text`s.
- **Navigation** (`navigation-3`): a pairing deep link's arguments are parsed by the core (`android-security` §5).
  "Paired / not paired" is a different start key, decided from stored state at launch.
- **Edge-to-edge** (`edge-to-edge`): a terminal view above the keyboard needs testing with the real IME on an
  emulator or phone — insets don't show in previews.
- **Testing** (`testing-setup`): ViewModel tests use a fake of the core's generated `FooInterface` and never load the
  `.so`; the only test that does is the release smoke test (§5).

## 2. Traps we hit

### 2.1 JDK 21, not the system Java

**Symptom:** Gradle/AGP fail on the JVM version on a rolling-release system whose default Java is 27.
**Rule:** Gradle runs on JDK 21 — a local copy (`~/.local/share/android-tools/jdk21`) as `JAVA_HOME` in the build
script, `actions/setup-java` with `java-version: "21"` in CI. Don't change the system default.

### 2.2 Compose BOM vs compileSdk

**Symptom:** after taking the newest Compose BOM the build demanded `compileSdk 37.1`, which no SDK platform offered
yet. **Rule:** a BOM's libraries set a minimum `compileSdk`. Pin the BOM to the newest version that builds with the
platform you can install (`android sdk list --all`) and move both together, in one place.

### 2.3 AGP 9: generated Kotlin goes into the `kotlin` source set

AGP 9 compiles Kotlin itself (no `org.jetbrains.kotlin.android` plugin; details in `agp-9-upgrade`). Generated UniFFI
bindings added to `java` are not compiled. Add them, and the core's `.so`, like this:
```kotlin
sourceSets["main"].kotlin.directories.add("build/generated/uniffi")
sourceSets["main"].jniLibs.directories.add("build/generated/jniLibs")
```
One build script builds the core, generates the bindings and runs Gradle; never let Gradle take a `.so` from an
earlier run (UniFFI checksum mismatch at load, `rust-mobile-core` §6).

### 2.4 `abiFilters` = the core's ABIs

```kotlin
defaultConfig {
    // Only the ABIs the Rust core is built for: elsewhere the app would install and crash at the first call.
    ndk { abiFilters += listOf("arm64-v8a", "x86_64") }
}
```
JNA's AAR ships `libjnidispatch.so` for every ABI (arm, mips, x86 …). Without the filter the APK installs on a 32-bit
phone and fails at the first Rust call. Check the APK with `android analyze app.apk`: `lib/` must hold exactly these.
`implementation("net.java.dev.jna:jna:<v>@aar")` — the `@aar` is what brings the native part.

### 2.5 The `android` CLI replaces sdkmanager

`sdkmanager` is gone; use `android sdk list --all` / `android sdk install …` (full reference: `android-cli`).

### 2.6 Emulator without KVM

On a machine with hardware virtualisation off (SVM/VT-x disabled in the BIOS) the emulator refuses to start. It runs
in software:
```sh
ANDROID_AVD_HOME=… ANDROID_I_WANT_MY_TCG=yes emulator -avd <name> -accel off -no-window -no-audio -no-boot-anim
```
- Use a light image (API 30, x86_64): it boots in ~7 minutes; newer images take much longer.
- "System UI isn't responding" during or after boot is the slow emulator, not the app — wait it out.
- Good for install + one screen + the core smoke test (§5), not for judging performance. Better: enable
  virtualisation in the BIOS or test on a phone over `adb`.

## 3. Structure and state with the core

- One `ComponentActivity`, screens are composables, one `ViewModel` per screen or flow holding the core objects.
- The ViewModel exposes `StateFlow<UiState>`; `UiState` is immutable (or the core's immutable record). Screens
  collect with `collectAsStateWithLifecycle()`.
- Core **objects** (`AutoCloseable`) are `close()`d in `onCleared()`; short-lived ones in `.use { }`.
- Core errors arrive as one exception class per error variant: catch them in the ViewModel and map them to UI
  state; never let one reach a composable. `InternalException` is a Rust panic — a core bug, report it.
- Depend on the generated `FooInterface`, not the class, and pass it in through the ViewModel's factory — that is
  what makes the fakes in the unit tests possible. Start without a DI framework.

## 4. Gates

All of them run locally before a commit and in CI on every change to `android/**` or the core. Verified on the
skeleton: each passes on clean code, and each failed on a planted fault of its kind.

Tools and licences (checked 09.12.2026): ktlint-gradle `org.jlleitschuh.gradle.ktlint` 15.0.0 (MIT) running ktlint
2.0.0 (MIT); detekt `dev.detekt` 2.0.0-alpha.7 (Apache-2.0); Android Lint and R8 come with AGP.

### 4.1 Build files

```kotlin
// android/build.gradle.kts
plugins {
    id("com.android.application") version "9.5.3" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.5.0" apply false
    id("org.jlleitschuh.gradle.ktlint") version "15.0.0" apply false
    id("dev.detekt") version "2.0.0-alpha.7" apply false
}
```
```kotlin
// android/app/build.gradle.kts
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.plugin.compose")
    id("org.jlleitschuh.gradle.ktlint")
    id("dev.detekt")
}

kotlin {
    compilerOptions {
        allWarningsAsErrors.set(true)
    }
}

detekt {
    buildUponDefaultConfig = true
    config.setFrom(rootProject.file("config/detekt.yml"))
    // no baseline: findings are fixed, not recorded
}

// The variant tasks see every Kotlin source, including the generated UniFFI bindings.
tasks.withType<dev.detekt.gradle.Detekt>().configureEach {
    exclude { it.file.path.contains("/build/") }
}

ktlint {
    version.set("2.0.0") // pin the engine too, not just the plugin
    android.set(true)
    filter { exclude { it.file.path.contains("/build/") } }
}

android {
    // …
    buildTypes {
        release {
            optimization {
                enable = true // R8 code shrinking + resource shrinking (AGP ≥ 9.3)
            }
            proguardFiles("proguard-rules.pro")
        }
    }
    lint {
        warningsAsErrors = true
        abortOnError = true
        checkReleaseBuilds = true
        error += "UnusedResources"
        // A library's lint jar built for another Lint version is skipped with a warning;
        // warningsAsErrors would fail every build on it. Bump the library first; disable only if that's not possible.
        disable += "ObsoleteLintCustomCheck"
    }
}
```
```yaml
# android/config/detekt.yml — on top of the default config
style:
  UnusedImport:
    active: true
  UnusedParameter:
    active: true
  UnusedPrivateClass:
    active: true
  UnusedPrivateFunction:
    active: true
  UnusedPrivateProperty:
    active: true
  UnusedVariable:
    active: true
```

### 4.2 Traps in the gates

- **The plain `detekt` task checks nothing here.** With detekt 2.0 and AGP 9 built-in Kotlin, `./gradlew detekt`
  reported 0 issues on a file with an unused private function and a `!!`; `detektMain` (and `detektRelease`)
  found both. Gate on **`detektMain`** (and `detektTest` once there are tests).
- **Generated code must be excluded** from detekt and ktlint: the variant tasks analysed the UniFFI bindings and
  failed with 134 findings, all in generated code we don't edit.
- **`warningsAsErrors` turns a broken library lint jar into a failed build**: lifecycle-runtime's lint checks
  reference APIs the current Lint doesn't have (`ObsoleteLintCustomCheck`). Hence the narrow `disable` above.
- **Lint found a real issue on day one:** `MissingApplicationIcon` — the skeleton has no `android:icon`.
- detekt 2.0 is a pre-release; support for AGP 9 built-in Kotlin came with 2.0.0-alpha.3 (release notes), so 1.23.x
  is no option. Its README lists Kotlin 2.4; it ran against our Kotlin 2.5 code. Pin the version and re-run the
  planted-fault check when bumping.
- `allWarningsAsErrors` catches real warnings (e.g. a deprecated API: `e: warnings found and -Werror specified`).
  Not every smell is a compiler warning — a needless `!!` passed the compiler and was caught by detekt.
- No `@Suppress` to get green. If a rule is wrong for a line, say why in a comment next to the suppression, and only
  for rules that aren't about dead code.

### 4.3 Tests

- **Unit tests** for ViewModels with a fake of the core's interface: no `.so`, no emulator.
- **UI tests** (Robolectric or on a device, setup via `testing-setup`) each with a **counter-proof**: run the test
  once against a deliberately broken screen (wrong text, missing state) and see it fail before trusting it green.
  A UI test that never failed proves nothing.

### 4.4 Build script and CI

The same line runs at the end of the app's build script (after the core and bindings are built) and in CI:
```sh
./gradlew ktlintCheck detektMain lintRelease testDebugUnitTest assembleRelease
```
AGP 9 creates unit-test tasks only for the tested build type: `testDebugUnitTest` exists, `testReleaseUnitTest`
doesn't. In CI: JDK 21, pinned actions, ktlint in check mode only (never `ktlintFormat`); a red gate blocks the
merge.

## 5. R8: only the keep rules JNA/UniFFI need

`optimization { enable = true }` (AGP ≥ 9.3) turns on R8 code and resource optimization (**Source:** Google's R8
guide; the older form is `isMinifyEnabled` + `isShrinkResources`). AndroidX, Kotlin and Compose ship their own
consumer rules — don't add rules for them, and never `-dontobfuscate`/`-dontshrink` or package-wide keeps of our own
code.

**JNA is the exception:** its AAR (5.19.1) contains **no** `proguard.txt`, and UniFFI's generated Kotlin registers
native methods with `Native.register` and passes JNA `Structure`s that JNA reads by reflection.
We keep them in `android/app/proguard-rules.pro` via `proguardFiles(...)` (measured); Google's guide names
`src/<variant>/keepRules/*.keep` as the place for the new DSL — either works, use one:
```proguard
# JNA (no consumer rules in its AAR) reflects on its own classes and on Structure subclasses.
-keep class com.sun.jna.** { *; }
-keep class * extends com.sun.jna.Structure { *; }
# UniFFI's generated bindings (package_name from uniffi.toml) are called through JNA.
-keep class uniffi.imkr_mobile.** { *; }
-dontwarn java.awt.**
```
**Measured (09.12.2026, API 30 emulator):** the minified release without these rules installs and crashes at start
with `UnsatisfiedLinkError: Can't obtain peer field ID for class com.sun.jna.Pointer` (R8 renamed JNA's fields).
With them it starts and shows `core 0.1.0` — and `com.sun.jna.Structure` and the UniFFI classes keep their names in
`build/outputs/mapping/release/mapping.txt`. The build itself succeeds either way: only running it shows the fault.
If you change `package_name` in `uniffi.toml`, change the third rule with it. Measured was all three keeps vs none;
whether a narrower set suffices is untested — narrow only with the same emulator check.

**Smoke test per release:** install the minified release APK on the emulator or a phone, open it, and check the first
screen shows the core version — the only test that loads the real `.so` through JNA after R8.
An unsigned release APK doesn't install; for this local test sign it with the debug key
(`signingConfig = signingConfigs.getByName("debug")` in a local-only build type or via an init script) — never ship
that signing config.
