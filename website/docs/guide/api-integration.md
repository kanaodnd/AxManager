# API Integration

AxManager allows third-party client applications to execute shell commands with elevated privileges (ADB or Root) using the **Axeron API**.

There are two primary methods for integrating AxManager into your app:
1. **Using Axerish with libsu** (Recommended for most apps that already use `libsu`)
2. **Using the Direct Axeron API** (Lower level, no `libsu` dependency)

---

## 1. Using Axerish + libsu

Axerish is a shell wrapper provided by AxManager that seamlessly integrates with the popular `libsu` library by topjohnwu. It allows your app to use AxManager's execution context transparently.

### Step 1: Add Dependencies

Add `libsu` and the Axeron API to your `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.topjohnwu.libsu:core:<latest_version>")
    // Make sure to check GitHub releases for the latest version
    implementation("com.github.fahrez182.AxManager:api:<latest_version>")
}
```

### Step 2: Initialize in Application

In your custom `Application` class, initialize `Axerish` and set it as the default shell builder for `libsu`:

```kotlin
import android.app.Application
import com.topjohnwu.superuser.Shell
import frb.axeron.Axerish

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        // 1. Initialize Axerish by passing your application's package name
        Axerish.initialize(packageName)

        // 2. Configure libsu to use Axerish as its shell
        Shell.setDefaultBuilder(
            Shell.Builder.create()
                .setCommands("sh", Axerish.axrun_path.absolutePath)
        )
    }
}
```

### Step 3: Execute Commands

Now you can use `Shell.cmd()` normally. The execution is automatically routed to AxManager's elevated environment!

```kotlin
import com.topjohnwu.superuser.Shell

// Run any command with elevated privileges
val result = Shell.cmd("uname -r").exec()

if (result.isSuccess) {
    println("Kernel version: ${result.out.joinToString("\n")}")
}
```

---

## 2. Using Direct Axeron API

If your app requires lower-level integration or you prefer not to include the `libsu` library, you can bind directly to the Axeron service.

### Step 1: Add Dependencies

Add the Axeron API and Provider to your `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.fahrez182.AxManager:api:<latest_version>")
    implementation("com.github.fahrez182.AxManager:provider:<latest_version>")
}
```

### Step 2: Declare the Provider

Add the `AxeronProvider` to your app's `AndroidManifest.xml`. This enables AxManager to send the IPC binder to your application.

```xml
<provider
    android:name="frb.axeron.provider.AxeronProvider"
    android:authorities="${applicationId}.axeron"
    android:exported="true"
    android:multiprocess="false" />
```

### Step 3: Listen for Binder & Execute

Wait for the AxManager service to connect using `Axeron.addBinderReceivedListenerSticky`, and then use `Axeron.newProcess` to run commands.

```kotlin
import frb.axeron.api.Axeron

// Listen for the connection to the AxManager service
Axeron.addBinderReceivedListenerSticky {
    // We are now connected to AxManager!

    // Execute a command directly
    val process = Axeron.newProcess("uname -r")

    // Read the output
    process.inputStream.bufferedReader().useLines { lines ->
        lines.forEach { println("Output: $it") }
    }

    // Wait for the command to finish
    val exitCode = process.waitFor()
    println("Command finished with exit code: $exitCode")
}
```
