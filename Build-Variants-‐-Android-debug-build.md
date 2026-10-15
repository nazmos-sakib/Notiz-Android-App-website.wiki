HTTP is suitable for this **local development setup using test accounts**. We’ll permit it only for `192.168.2.200` in debug builds.

One distinction for later: you can self-host HTTPS, but a **self-signed certificate is not automatically trusted by Android**. For a published app, a certificate from a publicly trusted authority is usually simpler. Android also supports explicitly configured private certificate authorities. [Android network security documentation](https://developer.android.com/privacy-and-security/security-config)

**1. Enable `BuildConfig` generation**

Open [app/build.gradle.kts](/Users/naz/Documents/Master-Arbeit/Thesis-Android-Apps/Notiz/app/build.gradle.kts).

Replace:

```kotlin
buildFeatures { compose = true }
```

with:

```kotlin
buildFeatures {
    compose = true
    buildConfig = true
}
```

Click **Sync Now** in Android Studio.

We’ll use `BuildConfig.DEBUG` to ensure the HTTP exception cannot apply to release builds.

**2. Create the debug directories**

In Android Studio’s terminal, from the project root:

```bash
mkdir -p app/src/debug/res/values
mkdir -p app/src/debug/res/xml
```

Switch Android Studio’s project panel to **Project** view if these directories are difficult to find.

**3. Add debug-only Parse connection settings**

Create:

```text
app/src/debug/res/values/parse_config.xml
```

Paste:

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="back4app_server_url" translatable="false">http://192.168.2.200:1337/parse/</string>
    <string name="back4app_app_id" translatable="false">notiz-dev</string>
    <string name="back4app_client_key" translatable="false">PASTE_PI_CLIENT_KEY_HERE</string>
</resources>
```

On the Pi, from `notiz-backend`, retrieve the client key:

```bash
cat secrets/parse_client_key
```

Replace `PASTE_PI_CLIENT_KEY_HERE` with that value.

**Use only `parse_client_key`.** Never put the master key or database passwords in Android.

These debug resources override the corresponding main resources. Keep the existing names for now; renaming them is unnecessary for connecting the Pi.

**4. Permit HTTP only to the Pi**

Create:

```text
app/src/debug/res/xml/network_security_config.xml
```

Paste:

```xml
<?xml version="1.0" encoding="utf-8"?>
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />

    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="false">192.168.2.200</domain>
    </domain-config>
</network-security-config>
```

Create:

```text
app/src/debug/AndroidManifest.xml
```

Paste:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:networkSecurityConfig="@xml/network_security_config" />
</manifest>
```

This manifest is merged into debug builds only. You do not need a global `usesCleartextTraffic="true"` setting. Android supports cleartext exceptions for specific destinations through network security configuration. [Android documentation](https://developer.android.com/privacy-and-security/security-config)

**5. Update the app’s URL validator**

Open [ParseContract.kt](/Users/naz/Documents/Master-Arbeit/Thesis-Android-Apps/Notiz/app/src/main/java/app/naz/notiz/data/remote/ParseContract.kt).

Add this import below the package declaration:

```kotlin
import app.naz.notiz.BuildConfig
```

Keep `object ParseContract` unchanged.

Replace the `Back4AppConfiguration` class at the bottom with:

```kotlin
data class Back4AppConfiguration(
    val applicationId: String,
    val clientKey: String,
    val serverUrl: String,
) {
    fun validated(): Back4AppConfiguration = apply {
        require(applicationId.isNotBlank()) {
            "Parse application ID is missing"
        }
        require(clientKey.isNotBlank()) {
            "Parse client key is missing"
        }

        val uri = runCatching { URI(serverUrl) }.getOrNull()

        val validAddress =
            uri != null &&
            !uri.host.isNullOrBlank() &&
            uri.rawUserInfo == null &&
            uri.rawQuery == null &&
            uri.rawFragment == null

        val secureEndpoint =
            validAddress && uri?.scheme == "https"

        val localDebugEndpoint =
            BuildConfig.DEBUG &&
            validAddress &&
            uri?.scheme == "http" &&
            uri.host == "192.168.2.200" &&
            uri.port == 1337 &&
            uri.path == "/parse/"

        require(secureEndpoint || localDebugEndpoint) {
            "Parse requires HTTPS, except for the configured Pi debug endpoint"
        }

        require(!serverUrl.contains("master", ignoreCase = true)) {
            "A master key must never be configured in the Android client"
        }
    }
}
```

This preserves HTTPS support and adds one exact HTTP exception for debug builds.

**6. Adapt the email-verification connection type**

Your new email-verification service casts connections directly to `HttpsURLConnection`. That cast would fail for HTTP.

Open [EmailVerificationService.kt](/Users/naz/Documents/Master-Arbeit/Thesis-Android-Apps/Notiz/app/src/main/java/app/naz/notiz/data/remote/EmailVerificationService.kt).

Replace:

```kotlin
import javax.net.ssl.HttpsURLConnection
```

with:

```kotlin
import java.net.HttpURLConnection
```

Replace:

```kotlin
val connection = URL(configuration.serverUrl.trimEnd('/') + "/verificationEmailRequest").openConnection() as HttpsURLConnection
```

with:

```kotlin
val connection = URL(
    configuration.serverUrl.trimEnd('/') + "/verificationEmailRequest"
).openConnection() as HttpURLConnection
```

`HttpsURLConnection` extends `HttpURLConnection`, so this works for either protocol. The validator still controls which URLs are allowed.

This prevents the HTTP cast failure; it **does not configure email delivery on the Pi**. Leave password-reset email, verification email, and Google sign-in out of the first connection test.

**7. Keep Parse initialization unchanged**

Your existing [NotizApplication.kt](/Users/naz/Documents/Master-Arbeit/Thesis-Android-Apps/Notiz/app/src/main/java/app/naz/notiz/NotizApplication.kt) already reads these resources and validates the configuration.

No change is needed there, or to the Parse metadata in the main manifest.

**8. Build and run the existing unit tests**

From the project root on your Mac:

```bash
JAVA_HOME='/Applications/Android Studio.app/Contents/jbr/Contents/Home' \
  ./gradlew :app:testDebugUnitTest :app:assembleDebug
```

Expected:

```text
BUILD SUCCESSFUL
```

If it fails, send the failing test or compiler error before installing.

**9. Install the debug build on both test devices**

In Android Studio:

1. Open **Build Variants**.
2. Select **debug** for the app module.
3. Connect the first device and click **Run**.
4. Repeat for the second device.
5. Keep both on the same home Wi-Fi as the Pi.

The package name remains unchanged, so this installs over the existing app if signing is compatible. You already cleared its storage for the backend reset.

**10. Test the Android connection**

Use a fresh email/password test account:

1. Register on device A.
2. Sign into the **same account** on device B.
3. Create a note on A and select its cloud/sync option.
4. Confirm it appears on B.
5. Edit the note on B and confirm the change appears on A.
6. Add a small image and confirm it loads on the other device.
7. Move the note to Trash and verify that it can be restored.

Keep the account until these checks finish.

If registration or synchronization fails, collect the relevant Android Logcat error and, on the Pi:

```bash
sudo docker compose logs --since=10m --tail=80 parse
```

**Start by completing steps 1–8 and send the build result.** Release builds will still use the existing main-resource backend settings; configuring the production Pi HTTPS endpoint remains a later step.



***

## Debug-only Parse connection settings in Android

In step 3, we configured your Android application to connect to your **self-hosted Parse Server on the Raspberry Pi** during development, while keeping the production configuration separate.

This uses an important Android feature called **Build Variants**, together with **Resource Overriding**.

### 1. Why do we need separate configurations?

Your Notiz application has two environments:

| Property | Debug | Release |
|---|---|---|
| Purpose | Development and testing | Published application |
| Backend | Raspberry Pi | Production Parse Server |
| Protocol | HTTP | HTTPS |
| Server | `192.168.2.200:1337` | Production domain |
| Application ID | `notiz-dev` | Production application ID |
| Test accounts | Yes | Real accounts |

During development, you want to communicate with your Raspberry Pi over your local Wi-Fi network.

However, when you publish the application, it should communicate with a properly secured HTTPS endpoint.

You could manually change the server URL every time you switch between debug and release builds, but that would be inconvenient and error-prone.

Android provides a better solution.

### 2. How Android Resource Overriding works

Android projects typically have this directory structure:

```text
app/
└── src/
    ├── main/
    │   └── res/
    │       └── values/
    │           └── parse_config.xml
    │
    ├── debug/
    │   └── res/
    │       └── values/
    │           └── parse_config.xml
    │
    └── release/
```

The important directories are:

**`main/`**

Contains resources and code shared by every build variant.

**`debug/`**

Contains resources and code used only when building the debug version.

**`release/`**

Contains optional resources and code specific to release builds.

When Android builds your application, Gradle combines the resources according to the selected build variant.

For example, suppose your main configuration contains:

```xml
<resources>
    <string name="back4app_server_url">
        https://api.example.com/parse/
    </string>
</resources>
```

And your debug configuration contains:

```xml
<resources>
    <string name="back4app_server_url">
        http://192.168.2.200:1337/parse/
    </string>
</resources>
```

Both files define a resource with the same name:

`back4app_server_url`

Android automatically chooses the appropriate value:

| Build command | Selected server |
|---|---|
| `assembleDebug` | `http://192.168.2.200:1337/parse/` |
| `assembleRelease` | `https://api.example.com/parse/` |

You don't need to write additional Kotlin code to switch between them.

This mechanism is called **resource overriding**.

### 3. Understanding the XML configuration

Your debug configuration contains three important values:

```xml
<resources>
    <string name="back4app_server_url" translatable="false">http://192.168.2.200:1337/parse/</string>
    <string name="back4app_app_id" translatable="false">notiz-dev</string>
    <string name="back4app_client_key" translatable="false">PASTE_PI_CLIENT_KEY_HERE</string>
</resources>
```

**Server URL**

```text
http://192.168.2.200:1337/parse/
```

This tells your Android application where to send Parse API requests.

- `192.168.2.200`: Your Raspberry Pi's local IP address.
- `1337`: The port used by Parse Server.
- `/parse/`: The API endpoint.
- `http`: The communication protocol.

**Application ID**

```text
notiz-dev
```

Parse Server uses this identifier to recognize which application is making a request.

It must match the `appId` configured in your Pi's `server.js`.

**Client key**

The client key is an application credential configured on your Parse Server.

Unlike the master key, it is intended to be included in client applications. It is not a secret that can securely authenticate individual users.

Your backend must therefore enforce authentication, access control lists, and class-level permissions independently.

### 4. How Kotlin accesses these values

Your application can read these resources using Android's standard resource system:

```kotlin
val serverUrl = getString(R.string.back4app_server_url)
val appId = getString(R.string.back4app_app_id)
val clientKey = getString(R.string.back4app_client_key)
```

Notice that this Kotlin code doesn't mention the Raspberry Pi or production server directly.

The code stays identical for both builds.

Gradle determines which values are included when compiling the application. This is the main advantage of resource overriding. 

### 5. What happens when you build the APK?

When you execute:

```bash
./gradlew assembleDebug
```

Gradle includes the debug configuration, so the resulting APK communicates with your Raspberry Pi.

When you execute:

```bash
./gradlew assembleRelease
```

Gradle excludes the debug-only configuration and uses the production values from `main`.

**Important:** The release APK does not automatically become secure simply because it is a release build. You must configure a valid HTTPS endpoint and ensure your release network-security settings do not permit unintended cleartext connections.

### 6. One important limitation

Although this configuration separates development and production endpoints, **Android resources are not a secure location for secrets**.

Values embedded in an APK can be extracted.

Therefore:

- Application ID: Safe to include.
- Parse client key: Can be included, but must not be treated as secret authentication.
- Parse master key: Never include.
- PostgreSQL credentials: Never include.
- Private encryption keys: Never include.

### 7. What I recommend for your Notiz application

Your current approach is appropriate for development.

However, when preparing the application for publication, I recommend maintaining three environments:

| Environment | Purpose | Backend |
|---|---|---|
| Debug | Local development | Raspberry Pi over local HTTP |
| Staging | Testing production-like behavior | HTTPS test server |
| Release | Published application | HTTPS production server |

The staging environment is optional but useful for testing authentication, synchronization, file uploads, and account deletion without risking production data.

Android supports this using **Product Flavors** and Build Types, so you can manage all three configurations without manually modifying server addresses. 

**In summary:** The `app/src/debug/res/values/parse_config.xml` file allows your debug APK to use the Raspberry Pi automatically, while your release APK retains a separate backend configuration.