# 20 — Security

Android security is layered: OS-level sandboxing, per-app permissions, encrypted storage, network hardening, and build-time obfuscation. Interviewers usually want to see that you understand the permission model, how to store secrets correctly, and what code-shrinking/obfuscation actually does.

## Platform security model

- **Process isolation** — each app runs as a Linux user with its own UID. Filesystems are sandboxed.
- **Permissions** — access to cross-cutting resources (camera, contacts, network) is gated.
- **SELinux** — mandatory access control layered on top.
- **App signing** — APKs are signed; Google Play additionally uses **Play App Signing**.
- **Verified Boot** — ensures device integrity from boot.

## Permissions

### Categories
- **Normal permissions** (`INTERNET`, `VIBRATE`) — granted at install; just `<uses-permission>` declaration.
- **Runtime / dangerous** (`CAMERA`, `ACCESS_FINE_LOCATION`) — must request at runtime on Android 6+.
- **Signature** — granted only to apps signed with the same certificate. Used for private APIs between your apps.
- **Special permissions** — require user action in Settings (`MANAGE_EXTERNAL_STORAGE`, `SYSTEM_ALERT_WINDOW`, `REQUEST_INSTALL_PACKAGES`).

### Requesting runtime permissions

Use the **Activity Result APIs** — the old `requestPermissions`/`onRequestPermissionsResult` is deprecated.

```kotlin
private val cameraPermission = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { granted ->
    if (granted) startCamera() else showRationale()
}

fun onCameraClick() {
    when {
        ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA)
            == PackageManager.PERMISSION_GRANTED -> startCamera()
        shouldShowRequestPermissionRationale(Manifest.permission.CAMERA) ->
            showRationaleThenRequest()
        else -> cameraPermission.launch(Manifest.permission.CAMERA)
    }
}
```

### Recent permission changes (must know)

- **Android 10**: background location requires separate `ACCESS_BACKGROUND_LOCATION`.
- **Android 11**: one-time permissions, auto-reset of unused permissions, scoped storage enforced.
- **Android 12**: approximate location option, Bluetooth `_CONNECT`/`_SCAN`/`_ADVERTISE` split from `ACCESS_FINE_LOCATION`.
- **Android 13**: `POST_NOTIFICATIONS` runtime permission, media permissions split (`READ_MEDIA_IMAGES` / `AUDIO` / `VIDEO`).
- **Android 14**: partial photo/video access (`READ_MEDIA_VISUAL_USER_SELECTED`), foreground service types required.
- **Android 15+**: further hardening; check platform changelogs before targeting.

## Scoped storage

Since Android 10, apps generally **cannot** access the shared external storage directly by path.

- **App-specific storage** (`getFilesDir`, `getExternalFilesDir`) — no permission needed.
- **Media files** — use `MediaStore` + the corresponding media permission.
- **Arbitrary documents** — Storage Access Framework (`ACTION_OPEN_DOCUMENT`).
- **Photo Picker** (API 33+, back-ported via Play) — pick images/videos without any storage permission. **Preferred**.

## Storing secrets & sensitive data

### Don't put secrets in the APK
- Keys in source, `BuildConfig`, resources, assets — all extractable. Embedding a "secret" in an app is obfuscation, not security.
- Prefer server-issued short-lived tokens.
- When you must obscure something, layer defenses (obfuscation + integrity checks + rate limiting on the server).

### Android Keystore

The right place for cryptographic keys. Keys generated there **never leave the secure hardware** (Titan M, Trusted Execution Environment). You can use them to sign/encrypt — but you can't extract the raw bytes.

```kotlin
val key = KeyGenParameterSpec.Builder(
    "my-key",
    KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
)
    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
    .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
    .setUserAuthenticationRequired(true)
    .build()

val gen = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
gen.init(key)
gen.generateKey()
```

### EncryptedSharedPreferences / EncryptedFile

From the **Jetpack Security library** (`androidx.security:security-crypto`). Thin wrapper over Android Keystore.

```kotlin
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val prefs = EncryptedSharedPreferences.create(
    context, "secure_prefs", masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM,
)
```

> `security-crypto` 1.1 is currently marked deprecated pending a rewrite. For new projects with simple needs, the **Tink** library directly is a supported alternative.

### BiometricPrompt for auth-gated keys

Require fingerprint/face before using a key (`setUserAuthenticationRequired(true)`) and authenticate with `BiometricPrompt` before `.doFinal(...)`.

## Network security

- **HTTPS everywhere** — cleartext is off by default since API 28.
- **`network_security_config.xml`** — declare cleartext exceptions (e.g., `localhost` in debug builds) and pinning.
- **Certificate pinning** — pin to a SubjectPublicKeyInfo hash; keep a backup pin; rotate both certs and app.
- **HSTS** — enforced server-side, but belt-and-suspenders.
- **Don't disable hostname verification** or trust all certs.

## Intent & component hygiene

- **`android:exported="false"`** by default; every exported component must be explicit on API 31+.
- **Validate incoming intents** — action, data, caller.
- **Signature permissions** for broadcasts/services shared between your apps.
- **`PendingIntent`** — use `FLAG_IMMUTABLE` unless you specifically need mutation (see [04](04-intents.md)).
- **File sharing** — `FileProvider` + `content://` URIs + `FLAG_GRANT_READ_URI_PERMISSION`.

## WebView security

- `setJavaScriptEnabled(true)` only if needed.
- Never expose `@JavascriptInterface` to untrusted content.
- `setAllowFileAccess(false)` / `setAllowContentAccess(false)` unless required.
- Use `WebSettings.setMixedContentMode(MIXED_CONTENT_NEVER_ALLOW)`.
- Load remote content with caution; prefer Chrome Custom Tabs for arbitrary URLs.

## R8 / ProGuard — shrinking, optimization, obfuscation

Since AGP 3.4, **R8** replaces ProGuard. Three things R8 does when you `minifyEnabled true`:

1. **Shrink** — remove unused classes/methods/fields.
2. **Optimize** — inlining, constant propagation, etc.
3. **Obfuscate** — rename what's left.

### Rules files (`proguard-rules.pro`)
Needed to **keep** things R8 can't prove are safe to remove or rename:
- Reflection targets (JSON models, Retrofit interfaces).
- Native method signatures (`-keepclasseswithmembers class * { native <methods>; }`).
- Classes referenced only from XML.
- Common libraries (Moshi, Retrofit, Room) ship their own rules in AARs via `consumer-rules.pro`.

### Enable & verify
```groovy
android {
    buildTypes {
        release {
            minifyEnabled true
            shrinkResources true
            proguardFiles getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
        }
    }
}
```

**Mapping file** (`build/outputs/mapping/release/mapping.txt`) — required to de-obfuscate stack traces. Upload it to Play Console or Crashlytics.

## App integrity & tamper detection

- **Play Integrity API** — verifies the device, app binary, and Google Play account.
- **SafetyNet Attestation** is deprecated in favor of Play Integrity.
- **Root detection libraries** are a cat-and-mouse game; don't rely on them alone.

## Common vulnerabilities

- **Log leakage** — logging tokens or PII. Scrub in release.
- **Exported components with no permission checks** — drive-by intents.
- **Implicit intents with sensitive data** — any app with a matching filter can intercept.
- **SQL injection** in ContentProviders — always parameterize.
- **Insecure deserialization** — don't trust binary input from other apps.
- **Cleartext HTTP** — catches sensitive traffic on open networks.
- **WebView XSS** / file-scheme abuse.
- **Unbound reflection through Intents** — old `Parcelable` extras bugs.

## Checklist for shipping

- [ ] `minifyEnabled true` + `shrinkResources true` in release.
- [ ] Mapping file uploaded to crash tool.
- [ ] All components have explicit `android:exported`.
- [ ] All `PendingIntent` use `FLAG_IMMUTABLE` (or justified mutability).
- [ ] Network security config declared; no cleartext in release.
- [ ] Permissions minimized; runtime permissions have rationale UI.
- [ ] Secrets not in source/assets; Keystore for per-device keys.
- [ ] Exported providers have permissions + input validation.
- [ ] Third-party SDK list reviewed for tracking/perf/security.

## Interview questions

- Install-time vs runtime vs signature permissions.
- How do you request a runtime permission correctly?
- What is the Android Keystore and why use it?
- Why is `FLAG_IMMUTABLE` required on modern `PendingIntent`s?
- What does R8 do beyond what ProGuard did?
- How do you keep Moshi/Retrofit classes from being renamed by R8?
- What changed with Android 11's scoped storage?
- How does certificate pinning work, and what's the rotation hazard?

## Sources

- Android security guide: https://developer.android.com/privacy-and-security
- App permissions overview: https://developer.android.com/guide/topics/permissions/overview
- Request permissions at runtime: https://developer.android.com/training/permissions/requesting
- Network security configuration: https://developer.android.com/privacy-and-security/security-config
- Android Keystore system: https://developer.android.com/privacy-and-security/keystore
- Jetpack Security (EncryptedSharedPreferences): https://developer.android.com/topic/security/data
- BiometricPrompt: https://developer.android.com/training/sign-in/biometric-auth
- Shrink, obfuscate, and optimize (R8): https://developer.android.com/build/shrink-code
- Play Integrity API: https://developer.android.com/google/play/integrity
- Security tips: https://developer.android.com/privacy-and-security/security-tips
- Privacy and security in Compose: https://developer.android.com/privacy-and-security/risks
