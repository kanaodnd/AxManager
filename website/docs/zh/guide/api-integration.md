# API 集成

AxManager 允许第三方客户端应用程序使用 **Axeron API** 在提权环境（ADB 或 Root）下执行 Shell 命令。

目前有两种主要方法将 AxManager 集成到您的应用中：
1. **使用 Axerish 与 libsu**（推荐，适用于大多数已使用 `libsu` 的应用）
2. **直接使用 Axeron API**（底层方法，无需依赖 `libsu`）

---

## 1. 使用 Axerish + libsu

Axerish 是 AxManager 提供的一个 Shell 包装器，它可以无缝集成到流行的 `libsu` 库中。这使得您的应用可以透明地使用 AxManager 的执行环境。

### 第一步：添加依赖

在您的 `build.gradle.kts` 中添加 `libsu` 和 Axeron API：

```kotlin
dependencies {
    implementation("com.github.topjohnwu.libsu:core:<最新版本>")
    // 请在 GitHub Releases 页面查看最新版本
    implementation("com.github.fahrez182.AxManager:api:<最新版本>")
}
```

### 第二步：在 Application 中初始化

在您自定义的 `Application` 类中，初始化 `Axerish` 并将其设置为 `libsu` 的默认 Shell 构建器：

```kotlin
import android.app.Application
import com.topjohnwu.superuser.Shell
import frb.axeron.Axerish

class MyApplication : Application() {
    override fun onCreate() {
        super.onCreate()

        // 1. 传入您的应用包名来初始化 Axerish
        Axerish.initialize(packageName)

        // 2. 配置 libsu 以使用 Axerish 作为其 Shell
        Shell.setDefaultBuilder(
            Shell.Builder.create()
                .setCommands("sh", Axerish.axrun_path.absolutePath)
        )
    }
}
```

### 第三步：执行命令

现在您可以像往常一样使用 `Shell.cmd()`。所有的执行命令都会自动路由到 AxManager 的提权环境中！

```kotlin
import com.topjohnwu.superuser.Shell

// 运行具有提升权限的任何命令
val result = Shell.cmd("uname -r").exec()

if (result.isSuccess) {
    println("内核版本: ${result.out.joinToString("\n")}")
}
```

---

## 2. 直接使用 Axeron API

如果您的应用需要更底层的集成，或者您不想引入 `libsu` 库，您可以直接绑定到 Axeron 服务。

### 第一步：添加依赖

在您的 `build.gradle.kts` 中添加 Axeron API 和 Provider：

```kotlin
dependencies {
    implementation("com.github.fahrez182.AxManager:api:<最新版本>")
    implementation("com.github.fahrez182.AxManager:provider:<最新版本>")
}
```

### 第二步：声明 Provider

在您的 `AndroidManifest.xml` 中添加 `AxeronProvider`。这允许 AxManager 将 IPC binder 发送到您的应用程序。

```xml
<provider
    android:name="frb.axeron.provider.AxeronProvider"
    android:authorities="${applicationId}.axeron"
    android:exported="true"
    android:multiprocess="false" />
```

### 第三步：监听 Binder 并执行

使用 `Axeron.addBinderReceivedListenerSticky` 等待 AxManager 服务连接，然后使用 `Axeron.newProcess` 来运行命令。

```kotlin
import frb.axeron.api.Axeron

// 监听与 AxManager 服务的连接状态
Axeron.addBinderReceivedListenerSticky {
    // 我们现在已连接到 AxManager！

    // 直接执行命令
    val process = Axeron.newProcess("uname -r")

    // 读取输出
    process.inputStream.bufferedReader().useLines { lines ->
        lines.forEach { println("输出: $it") }
    }

    // 等待命令完成
    val exitCode = process.waitFor()
    println("命令完成，退出码为: $exitCode")
}
```
