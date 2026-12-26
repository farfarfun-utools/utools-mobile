# FunMobile

Android application with built-in FunOTP and FunLink views. The app reuses their backup formats and pure business logic; it does not install or run `.upxs` packages.

## Screenshots

These previews use sample data and the UI bundled in the Android APK, rendered at a 390px mobile viewport.

<p>
  <img src="docs/screenshots/otp.png" alt="OTP codes" width="250">
  <img src="docs/screenshots/bookmarks.png" alt="Bookmarks" width="250">
  <img src="docs/screenshots/bookmark-edit-dark.png" alt="Bookmark editor in dark mode" width="250">
</p>

## First version

- OTP: TOTP, HOTP and Steam codes, add or edit an account, scan an `otpauth://` QR code with the camera/file picker, import and export FunOTP JSON backups.
- Bookmarks: search, filter by category, choose among a bookmark's HTTP(S) URLs, edit all category assignments, favorites, trash and restore, import and export FunLink JSON backups.
- The interface follows the Android system light/dark setting. The Android back button closes a sheet before leaving the current view.
- Android data is stored with `@aparajita/capacitor-secure-storage` using AES-GCM, Android Keystore and SharedPreferences. Browser development mode uses `localStorage` and is not secure storage.

The Android app icon uses the shared farfarfun brand asset from `farfarfun/farfarfun-web/brand`.

The phone app and desktop uTools plugins currently keep **separate local data**. Importing a backup replaces the phone's data for that module after confirmation. There is no automatic sync yet.

OTP exports in the current source default to password protection using PBKDF2-SHA256 (600,000 iterations) and AES-256-GCM. Choose a passphrase of at least 12 characters and store it separately. The app does not save or recover it. A wrong password or damaged encrypted file leaves existing data intact.

Legacy plaintext JSON still imports. FunMobile v0.1.1 and earlier and FunOTP v1.0.5 and earlier require plaintext. Only use the explicit plaintext option for a trusted destination. Anyone with a plaintext OTP backup can generate your codes. Bookmark backups remain plaintext and may include private notes.

If stored data cannot be read, that module stops writes and cannot export an empty replacement backup. A valid backup can still be imported to recover it.

## Build

Download the Android test APK from the [latest published release](https://github.com/farfarfun-utools/utools-mobile/releases/latest) or the `funmobile-debug-apk` artifact of a successful [Android workflow](https://github.com/farfarfun-utools/utools-mobile/actions/workflows/android.yml). The APK uses a debug key and is intended for testing.

Pushing a `vX.Y.Z` tag builds the tagged sources, checks the package and Android versions, and publishes the APK and `SHA256SUMS` after tests pass. To publish an existing tag that has no release, run **Android** on `master` with `release_tag` set to that tag. Leave it empty for an artifact-only build. Existing releases are never overwritten.

When upgrading from v0.1.0, export both OTP and bookmark backups from the old app and store them outside the app. Check that both backup files are readable and contain the expected accounts and bookmarks before uninstalling the old app. The Actions runners generate different debug signing certificates, so Android requires a fresh install. Import both backups after installing the new APK.

For development in an environment that permits local builds, use `sh build.sh` to run tests and build web assets, or `RUN_ANDROID=1 sh build.sh` to also sync Capacitor and build the debug APK with Gradle. This workspace runs builds and tests through GitHub Actions.

## Source

The desktop business modules are copied into `src/shared/` at the versions listed in [NOTICE.md](NOTICE.md). When either plugin changes its data format or OTP rules, update those modules and the compatibility test together.
