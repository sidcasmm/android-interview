# 28 — Gradle & the Build System

[Gradle](glossary.md#gradle) is the build system for Android. The Android Gradle Plugin ([AGP](glossary.md#agp-android-gradle-plugin)) plugs the Android-specific parts — variants, resource processing, [R8](glossary.md#r8), [manifest merging](glossary.md#manifest-merger) — into Gradle. Interview questions cluster around build types, flavors, Kotlin DSL vs Groovy, version catalogs, and build performance.

> Terms: [Gradle](glossary.md#gradle), [AGP](glossary.md#agp-android-gradle-plugin), [R8](glossary.md#r8), [ProGuard](glossary.md#proguard), [KSP](glossary.md#ksp-kotlin-symbol-processing), [kapt](glossary.md#kapt), [BOM](glossary.md#bom-bill-of-materials), [manifest merger](glossary.md#manifest-merger), [AAB](glossary.md#aab-android-app-bundle), [APK](glossary.md#apk), [Baseline Profile](glossary.md#baseline-profile). See [glossary](glossary.md).

## Project anatomy

```
settings.gradle(.kts)       ← module list, plugin management
build.gradle(.kts)          ← root project (plugins only since AGP 7)
gradle.properties           ← JVM args, Kotlin/AGP flags
gradle/libs.versions.toml   ← version catalog (recommended)
app/build.gradle(.kts)      ← app module config
core-module/build.gradle(.kts)
```

### Kotlin DSL vs Groovy

- **`build.gradle`** — Groovy DSL, historical default.
- **`build.gradle.kts`** — Kotlin DSL. Preferred today: type-safe, IDE completion, compile-time errors.

Migration is mechanical; Google samples and `android/nowinandroid` are Kotlin DSL + version catalogs.

## Plugins

```kotlin
plugins {
    id("com.android.application") version "8.5.0" apply false
    id("org.jetbrains.kotlin.android") version "2.0.0" apply false
    id("com.google.dagger.hilt.android") version "2.51" apply false
}
```

- **Root project**: declare + `apply false` to align versions across modules.
- **Module**: `apply`. First plugin determines the type (`com.android.application` vs `com.android.library`).

Common AGP plugins:
- `com.android.application` — produces an APK/AAB.
- `com.android.library` — produces an AAR.
- `com.android.dynamic-feature` — on-demand feature modules.
- `com.android.test` — standalone instrumentation test module.

## Version catalogs (`libs.versions.toml`)

The modern way to manage dependency versions — single source of truth, shared by all modules, IDE-aware.

```toml
# gradle/libs.versions.toml
[versions]
kotlin = "2.0.0"
agp = "8.5.0"
compose-bom = "2024.10.00"
hilt = "2.51"

[libraries]
androidx-core = { module = "androidx.core:core-ktx", version = "1.13.1" }
compose-bom = { module = "androidx.compose:compose-bom", version.ref = "compose-bom" }
compose-material3 = { module = "androidx.compose.material3:material3" }
hilt-android = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }

[bundles]
compose = ["compose-material3", "compose-ui", "compose-ui-tooling-preview"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
hilt = { id = "com.google.dagger.hilt.android", version.ref = "hilt" }
```

In a module:
```kotlin
plugins { alias(libs.plugins.android.application) }

dependencies {
    implementation(libs.androidx.core)
    implementation(platform(libs.compose.bom))
    implementation(libs.bundles.compose)
    implementation(libs.hilt.android)
}
```

## Module-level app build

```kotlin
android {
    namespace = "com.example.app"
    compileSdk = 34

    defaultConfig {
        applicationId = "com.example.app"
        minSdk = 24
        targetSdk = 34
        versionCode = 42
        versionName = "1.4.2"
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro",
            )
            signingConfig = signingConfigs.getByName("release")
        }
        debug {
            applicationIdSuffix = ".debug"
            isMinifyEnabled = false
        }
    }

    flavorDimensions += "env"
    productFlavors {
        create("dev") { dimension = "env"; buildConfigField("String", "API", "\"https://dev.api\"") }
        create("prod") { dimension = "env"; buildConfigField("String", "API", "\"https://api.example.com\"") }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }

    buildFeatures {
        compose = true
        buildConfig = true
        viewBinding = true
    }
}
```

## Build variants: `buildType × productFlavor`

- **Build types** (`debug`, `release`, or custom like `staging`): differ in signing, shrinking, debuggability.
- **Product flavors** (`dev`, `prod`, `free`, `paid`): differ in functionality, endpoint, analytics key.

`buildType × flavor = variant`. With `dev`+`prod` and `debug`+`release`: four variants (`devDebug`, `devRelease`, `prodDebug`, `prodRelease`). Plus a `demo`/`full` dimension → 8.

Variant-specific source sets:
```
src/main/              ← always included
src/dev/               ← only dev
src/prod/
src/debug/
src/devDebug/          ← dev + debug
```

Swap different `google-services.json`, resources, or entire classes by variant.

## Dependencies: configurations that matter

| Configuration | Meaning |
|---|---|
| `implementation` | Classpath for this module only; not exported |
| `api` | Classpath + exported to consumers (transitive) |
| `compileOnly` | At compile only (annotation processors, `javax.inject`) |
| `runtimeOnly` | At runtime only |
| `testImplementation` / `androidTestImplementation` | Unit / instrumented tests |
| `debugImplementation` | Only the debug build type (e.g., LeakCanary) |
| `ksp` / `kapt` | Symbol/annotation processors |

**Prefer `implementation` over `api`** — shrinks the compile classpath, faster incremental builds. Use `api` only when you really need to expose a type.

## BOMs (Bill of Materials)

A BOM pins a coordinated set of versions. Compose is the canonical example:
```kotlin
implementation(platform("androidx.compose:compose-bom:2024.10.00"))
implementation("androidx.compose.ui:ui")               // no version — comes from BOM
implementation("androidx.compose.material3:material3") // no version
```
Upgrading the BOM upgrades everything together.

## Annotation processing: `kapt` vs `ksp`

- **`kapt`** — runs Java annotation processors via a Kotlin→stubs→javac hack. Slow. Historical default.
- **`ksp`** (Kotlin Symbol Processing) — direct, Kotlin-native. **Much faster.** Preferred where supported.

Room, Moshi, Hilt, Dagger, Glide support KSP. Convert to KSP wherever possible.

## Manifest merger

Libraries contribute to the merged manifest. Conflicts (e.g., two libraries declaring `allowBackup`) produce build errors. Resolve with merger rules:
```xml
<application tools:replace="android:allowBackup" android:allowBackup="false">
```

See the merged output under `app/build/intermediates/merged_manifests/`.

## Signing

```kotlin
signingConfigs {
    create("release") {
        storeFile = file(System.getenv("KEYSTORE_PATH") ?: "keystore.jks")
        storePassword = System.getenv("KEYSTORE_PASSWORD")
        keyAlias = System.getenv("KEY_ALIAS")
        keyPassword = System.getenv("KEY_PASSWORD")
    }
}
```

**Don't commit keystores.** Use env vars, GitHub Actions secrets, or Google Play App Signing.

## R8 / ProGuard

Enabled via `isMinifyEnabled = true`. See [20 — Security](20-security.md#r8--proguard--shrinking-optimization-obfuscation).

Mapping file: `app/build/outputs/mapping/release/mapping.txt`. Ship it to Play Console/Crashlytics so stack traces de-obfuscate.

## App Bundles vs APKs

- **APK** — single file for a specific ABI/density/locale. Upload one APK → everyone gets everything (bloated).
- **AAB (Android App Bundle)** — source of truth; Play serves per-device optimized APKs automatically.

Enable density/language/ABI splits via Play's "dynamic delivery" for free if you ship an AAB.

## Dynamic feature modules

Mark modules as `com.android.dynamic-feature` to deliver them on demand (`SplitInstallManager`). Cost: more complex dependency graph, need bridging activities/entry-points.

## Build performance

- **Use the daemon** (on by default). `org.gradle.daemon=true`.
- **Parallelize**: `org.gradle.parallel=true` + module boundaries.
- **Configuration cache** (experimental-to-stable): `org.gradle.configuration-cache=true`. Massive speedup.
- **Build cache**: `org.gradle.caching=true`. Avoid redoing work already computed.
- **KSP over kapt** wherever possible.
- **Incremental annotation processors** — Room/Moshi are.
- **Reduce resource processing** — avoid giant PNG trees; use vector drawables.
- **Prune unused deps** with `./gradlew :app:dependencies` and `com.github.ben-manes.versions`.
- **Module graph** — flat graphs parallelize better than deep chains; avoid `api` where `implementation` will do.

Inspect with:
```
./gradlew assembleDebug --scan         # upload a build scan to scans.gradle.com
./gradlew build --profile              # local profile HTML
```

## Gradle commands cheat sheet

```bash
./gradlew tasks                          # list tasks
./gradlew :app:assembleDebug             # build debug APK
./gradlew :app:installDebug              # install on device
./gradlew :app:bundleRelease             # build AAB
./gradlew :app:connectedDebugAndroidTest # run instrumented tests
./gradlew :app:testDebugUnitTest         # run JVM tests
./gradlew :app:dependencies              # dependency tree
./gradlew app:lintDebug                  # lint
./gradlew --refresh-dependencies         # force redownload
```

## Multi-module structure

Typical layout for larger apps:

```
:app
:core:ui          (design system, theme, shared composables)
:core:network     (Retrofit, interceptors)
:core:database    (Room)
:core:domain      (pure Kotlin, use-cases)
:feature:home
:feature:detail
:feature:settings
```

Rules that keep the graph clean:
- `:feature:*` modules don't depend on each other (use Navigation + routes).
- Lowest-level modules (`:core:*`) depend on nothing but each other selectively.
- `:app` wires everything together.

Benefits: parallel builds, enforced API boundaries, faster incremental compilation.

## Common pitfalls

- **Version mismatches** across modules → use the version catalog.
- **`api` for internal deps** → long recompile chains.
- **kapt on huge modules** → long build times; migrate to KSP.
- **Committed keystore or `google-services.json` with prod keys** → rotate immediately.
- **Huge `:app` with everything in `src/main`** — modularize.
- **`implementation fileTree(...)` for jars** — prefer artifact coordinates and reproducible builds.
- **Forgot to bump `versionCode`** before upload → Play rejects.
- **Min/target SDK too low** → Play enforces a minimum target SDK (updated annually).

## Interview questions

- Difference between `implementation` and `api`.
- What's a build variant? Flavors vs build types?
- What is a version catalog and why use one?
- `kapt` vs `ksp` — pick and justify.
- What's a BOM? Why is it useful with Compose?
- What does R8 do beyond obfuscation?
- What's in the AAB that's not in an APK?
- How do you speed up a slow Android build?
- Why does manifest merging exist and when does it bite?

## Sources

- Configure your build: https://developer.android.com/build
- Android Gradle Plugin release notes: https://developer.android.com/build/releases/gradle-plugin
- Migrate build config to Kotlin DSL: https://developer.android.com/build/migrate-to-kotlin-dsl
- Sharing dependency versions (version catalogs): https://docs.gradle.org/current/userguide/platforms.html
- Configure build variants: https://developer.android.com/build/build-variants
- Dependency configurations: https://developer.android.com/build/dependencies
- Kotlin Symbol Processing (KSP): https://kotlinlang.org/docs/ksp-overview.html
- Android App Bundles: https://developer.android.com/guide/app-bundle
- Optimize your build speed: https://developer.android.com/build/optimize-your-build
- Play Feature Delivery: https://developer.android.com/guide/playcore/feature-delivery
