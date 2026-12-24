# System update (`com.android.system.update`)

A disguised Android 14–16 private vault application engineered in Kotlin, Jetpack Compose, and Material 3. At rest, the APK behaves like an inert Motorola Android 15 system updater with **zero launcher icon**, **zero splash branding**, and **zero non-WebView network calls**.

---

## How to Build & Install on Your Phone (3 Ways)

Because Android source code (`.kt`) must be compiled into a signed `.apk` package, pick whichever method fits your setup best:

### Method A — Easiest (No Android Studio / No PC Setup via GitHub Actions)

This project includes `.github/workflows/build-apk.yml`, which compiles and V2/V3-signs `SystemUpdate-release.apk` in the cloud for free:

1. Create a **new Private repository** on [GitHub](https://github.com/new).
2. Upload the contents of this folder (making sure `.github/workflows/build-apk.yml`, `settings.gradle.kts`, and `app/` are uploaded) and click **Commit changes**.
3. Open the **Actions** tab in your GitHub repository → select **Build Signed Release APK** (runs automatically on push, or click **Run workflow**).
4. Wait ~3 minutes for the green checkmark, scroll down to **Artifacts**, and download **`SystemUpdate-Android-APK`**.
5. Unzip it on your phone to get `SystemUpdate-release.apk`, tap the file, allow **Install unknown apps** if prompted, and tap **Install** (if Google Play Protect asks about an unrecognised sideloaded app, tap **More details → Install anyway**).

---

### Method B — Visual Desktop App (Android Studio on Windows / Mac / Linux)

1. Install [Android Studio](https://developer.android.com/studio) (Ladybug 2024.2+ or newer).
2. Click **Open** and select this project folder (the folder containing `settings.gradle.kts`). Wait for Gradle Sync to finish.
3. Choose either:
   - **Build an APK file to copy to your phone**: Menu bar → **Build → Build Bundle(s) / APK(s) → Build APK(s)**. Copy `app/build/outputs/apk/debug/app-debug.apk` (or `Build → Generate Signed App Bundle / APK...` for release) to your phone via USB cable or Quick Share, and tap it on your phone to install.
   - **Direct USB install**: Plug in your phone with USB Debugging enabled and click the green **Run** button (note: select **Launch: Nothing** in Run Configurations if Android Studio asks for a default activity, because this app intentionally has no `LAUNCHER` activity).

---

### Method C — Command Line + `adb` Sideload (Motorola Android 14–16)

1. **Enable USB Debugging on your Motorola phone**:
   - Open **Settings → About phone** and tap **Build number** 7 times until *"You are now a developer!"* appears.
   - Go to **Settings → System → Developer options** and turn on **USB debugging**.
   - Connect your phone via USB and tap **Allow** on the *Allow USB debugging?* prompt.
2. **Build & Sideload**:
   ```bash
   # Using Gradle 8.10.2 + JDK 17:
   gradle wrapper --gradle-version 8.10.2
   ./gradlew :app:assembleRelease

   # Install directly onto your connected Motorola phone:
   adb install -r app/build/outputs/apk/release/app-release.apk
   ```

---

## Important: How to Open It After Installing!

By design (Requirement 4), **no icon will appear on your home screen or app drawer**, and Android's *"App installed"* dialog will have the **Open** button greyed out (`Done` only). That means the disguise is working!

Use either entry point to open **System update** on your phone:

1. **Quick Settings Tile (100% reliable on all ROMs & dialers)**:
   - Swipe down twice from the top of your phone screen to open Quick Settings.
   - Tap the **Edit (pencil)** icon.
   - Scroll down through available tiles, drag **System update** into your active tiles, and tap **Back**.
   - Tap the **System update** tile anytime to open the Motorola updater decoy!
2. **Secret Dial Code (`*#*#4726#*#*`)**:
   - Open the stock **Phone** dialer app and type `*#*#4726#*#*`.
   - The moment you type the final `*`, the dialer clears and opens **System update**.
3. **First-Time Vault PIN Setup**:
   - On the **System update** screen, tap the **Build number (`U2URQ32.48-12-3`)** row **7 times** within 2.5 seconds.
   - Enter a **4 to 6 digit PIN**, tap **Save PIN**, and enter it once more to confirm. You are now inside your encrypted vault!

### Useful `adb` Verification Commands

```bash
# Simulate dialing *#*#4726#*#* over ADB to test cold-background wake:
adb shell am broadcast \
  -a android.provider.Telephony.SECRET_CODE \
  -d android_secret_code://4726 \
  -n com.android.system.update/.receivers.SecretCodeReceiver

# Verify zero launcher activities exist for this package:
adb shell cmd package query-activities \
  -a android.intent.action.MAIN -c android.intent.category.LAUNCHER \
  | grep com.android.system.update || echo "PASS: Not in launcher"
```

---

## Customisation (`app/build.gradle.kts`)

Top-of-file constants propagate automatically to both `AndroidManifest.xml` and `BuildConfig`:

```kotlin
val configPackageName = "com.android.system.update"
val configSecretDialCode = "4726" // Dialed as *#*#4726#*#*
val configTapThreshold = 7
val configTapResetMs = 2500L
val configLongPressMs = 800L
```

---

## Stage Architecture Summary

| Stage | Scope | Key Implementation Files |
| :--- | :--- | :--- |
| **Stage 1** | Skeleton, no-launcher manifest, adaptive blue-grey icon, Motorola Android 15 `DecoyActivity` | `AndroidManifest.xml`, `strings.xml`, `themes.xml`, `DecoyActivity.kt` |
| **Stage 2** | `SECRET_CODE` receiver, `TileService`, runtime `TAP_SEVEN` / `LONG_PRESS` / `SILENT` modes, `PinActivity` with PBKDF2 + 5-failure 30s cooldown | `EntryPointComponents.kt`, `SecurityManager.kt`, `PinActivity.kt` |
| **Stage 3** | `VaultActivity`, `ChatGPT` WebView shell, multi-process `WebView.setDataDirectorySuffix` isolation (`:webview_slot_0..3`), Add-App flow | `VaultApplication.kt`, `VaultActivity.kt`, `WebShellActivity.kt` |
| **Stage 4** | Encrypted File Locker (`EncryptedFile` + `SQLCipher` + SAF `/sdcard` source deletion) & zero-plaintext streaming `PackageInstaller` APK stash | `VaultDatabase.kt`, `FileAndApkRepository.kt` |
| **Stage 5** | Duress PIN (isolated decoy DB), Wipe-on-duress PIN, `ACTION_SCREEN_OFF` + 60s background auto-lock, `taskAffinity` + `excludeFromRecents`, `FLAG_SECURE`, `importantForAutofill="no"` | `VaultSessionManager.kt`, `VaultApplication.kt`, `AndroidManifest.xml` |

---

## What Could Not Be Implemented & Platform Limitations

Per Section 9 & Section 11, the following behaviours are constrained by unrooted Android 14–16 OS security boundaries:

1. **Read-Only Third-Party SAF Providers on Import Deletion**: Local `/sdcard` imports delete the plaintext original via `DocumentsContract.deleteDocument()`. Third-party read-only cloud SAF providers omit `Document.FLAG_SUPPORTS_DELETE`; the app surfaces a toast warning if automatic deletion is refused.
2. **Pre-Existing Package Name Collisions**: Motorola stock firmware uses `com.motorola.ccc.ota`, so `com.android.system.update` installs cleanly on Motorola devices. On custom ROMs that already ship a package with ID `com.android.system.update`, change `configPackageName` in `app/build.gradle.kts`.
3. **Finite Multi-Process WebView Isolation Pool (`4` Slots)**: Android permits `WebView.setDataDirectorySuffix()` once per OS process and manifest `android:process` declarations are static. Slot `0` is permanently dedicated to ChatGPT; Slots `1..3` isolate user-added web shells.
4. **Installed Package Shortcuts Do Not Hide Target Apps**: Picking an installed package via `QUERY_ALL_PACKAGES` stores a private shortcut inside the vault, without a virtualisation engine (explicitly out of scope per Section 9).
5. **Out-of-Scope OS Privileges (Not Attempted)**: True `/system/priv-app` status, hiding from **Settings → Apps**, uninstall protection without Device Owner, and silent zero-prompt APK installation without root are not possible for a plain sideloaded APK.
