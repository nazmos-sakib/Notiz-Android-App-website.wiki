# Development setup and verification

Source review: 2026-10-10. Commands assume a shell in the repository root unless stated otherwise.

## Toolchain

Use an Android Studio installation able to import the checked-in Android Gradle Plugin. Source of truth: [version catalog](../gradle/libs.versions.toml), [app build](../app/build.gradle.kts), [wrapper](../gradle/wrapper/gradle-wrapper.properties), and [daemon criteria](../gradle/gradle-daemon-jvm.properties).

| Setting | Current source |
|---|---|
| Gradle wrapper | 9.3.1; use `./gradlew`, not a separately installed Gradle |
| Android Gradle Plugin | 9.1.1 |
| Gradle daemon JVM | 21, selected through daemon toolchain criteria |
| Java source/target compatibility | 17; distinct from the JVM running Gradle |
| Compile SDK | 36, minor API level 1 |
| Target / minimum SDK | 36 / 24 |
| Parse Android SDK | 4.4.0 |
| Node for all backend tools | 22 or newer; Cloud Code package alone declares >=18 |

Install the Android SDK platform required by the build through SDK Manager. Set `sdk.dir` in an untracked `local.properties` if Android Studio does not create it. On a first build, network access is needed to obtain the wrapper, toolchain and dependencies. `--offline` only works after they are cached.

```sh
./gradlew --version
node --version
```

## Backend configuration for development

The main resources point to the released service. Use a separate development Parse application/database and disposable accounts for development. The backend runtime itself is not provisioned by this repository; obtain its configuration from the Pi operator or create a separate compatible deployment using the [backend contract](../backend/README.md).

Create the ignored file `app/src/debug/res/values/parse_config.xml`:

```xml
<resources>
    <string name="parse_server_url" translatable="false">https://YOUR-DEVELOPMENT-HOST/parse/</string>
    <string name="parse_app_id" translatable="false">YOUR-DEVELOPMENT-APP-ID</string>
    <string name="parse_client_key" translatable="false">YOUR-DEVELOPMENT-CLIENT-KEY</string>
</resources>
```

Replace all placeholders. Resource overlays affect debug builds only. [ParseConfiguration](../app/src/main/java/app/naz/notiz/data/remote/ParseContract.kt) rejects missing values and insecure endpoints, except the specifically allowed debug URL `http://192.168.2.119:1337/parse/`. Its [debug network policy](../app/src/debug/res/xml/network_security_config.xml) must agree with that exception. Do not assume another LAN IP will work without updating both policies. Prefer HTTPS for other endpoints.

Only public application/client identifiers belong in Android configuration. Master keys, database URIs, OAuth client secrets and server credentials remain server-side. Google sign-in also needs the permitted Web client ID, package/signing fingerprints and server audience described in the [backend guide](../backend/README.md). A successful build does not verify those settings.

## Build and run

```sh
./gradlew assembleDebug
adb devices
./gradlew installDebug
```

Open Notiz on the emulator/device. The APK is `app/build/outputs/apk/debug/app-debug.apk`. An emulator must meet minimum API 24; Google sign-in needs an appropriate Google-enabled environment. If an installed release uses the same package with a different signing certificate, use a separate emulator/device to avoid discarding existing local data.

## Local automated checks

```sh
./gradlew testDebugUnitTest lintDebug assembleDebug
npm test --prefix backend/cloud
```

Results: `app/build/reports/tests/testDebugUnitTest/index.html`, `app/build/test-results/testDebugUnitTest/`, and `app/build/reports/lint-results-debug.html`. The Node tests use a mocked Parse runtime; they do not connect to the Pi.

For focused development:

```sh
./gradlew testDebugUnitTest --tests 'app.naz.notiz.data.sync.*'
./gradlew testDebugUnitTest --tests 'app.naz.notiz.data.local.DatabaseMigrationTest'
./gradlew connectedDebugAndroidTest
```

The last command requires a connected emulator/device and runs only the instrumented suite; it does not replace the [two-device acceptance procedure](TWO_DEVICE_TESTING.md).

| Change | Relevant test areas |
|---|---|
| Editor and serialization | `EditorAutosaveTest`, `FormattingTest`, `TableSerializationTest` |
| Schema or account scope | `DatabaseMigrationTest`, `AccountScopeTest`, `OfflineNoteRepositoryTest` |
| Synchronization | `AutomaticSyncCoordinatorTest`, `RevisionConflictTest`, `RemoteNoteApplierTest`, `SyncPageCursorTest`, `SyncFailurePolicyTest` |
| Media and backup | `AttachmentCryptoTest`, `SyncAttachmentStorageTest`, `ManagedFileDeletionTest`, `BackupArchiveTest`, `BackupRoundTripTest` |
| Authentication and policy | `ParseContractTest`, `GoogleAuthTest`, `AccountValidationTest`, `AccountViewModelTest`, `PrivacyPolicyTest` |
| Cloud Code/deletion | `backend/cloud/main.test.js`, `backend/cloud/account-lifecycle.test.js` |

Test files live under [app/src/test](../app/src/test/java/app/naz/notiz/) and [backend/cloud](../backend/cloud/).

## Backend administration and live checks

For schema administration, install the locked dependency with `npm ci --prefix backend/scripts`, then follow [setup instructions](../backend/scripts/README.md). The setup tool changes classes, permissions and indexes; it is not an ordinary test command. It requires `NOTIZ_PARSE_SERVER_URL`, `NOTIZ_PARSE_APP_ID`, `NOTIZ_PARSE_MASTER_KEY`, and optionally `NOTIZ_PARSE_MONGODB_URI` (required for complete index setup).

Live testing requires explicit `NOTIZ_PARSE_SERVER_URL`, `NOTIZ_PARSE_APP_ID` and `NOTIZ_PARSE_CLIENT_KEY`. Follow [TWO_DEVICE_TESTING.md](TWO_DEVICE_TESTING.md); `sh backend/live-backend-test.sh` invokes the same integration suite. These tests create/delete disposable accounts. Keep master credentials out of client test environments.

## Release work

Use the [release checklist](release/RELEASE_CHECKLIST.md). Record signing ownership, artifact checksum, version code, source commit and backend compatibility. The checked-in release build configuration enables shrinking but does not establish your signing/Play upload process. Confirm those operational details with the maintainer; do not infer a production-ready signed artifact from `assembleRelease` alone.
