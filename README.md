# Cocos Creator 3.8.7 Android Game SDK · AppCompat 版

[下载 game-sdk.jar](https://github.com/lckj686/google-game-sdk/releases/download/v3.8.7-appcompat.1/game-sdk.jar) · [发布说明](https://github.com/lckj686/google-game-sdk/releases/tag/v3.8.7-appcompat.1) · [仓库内的 JAR](dist/game-sdk.jar)

这是基于 [cocos/google-game-sdk 的 9d08834](https://github.com/cocos/google-game-sdk/commit/9d088342ffc53f1fc186c8b0335202330fc0c710) 编译的社区适配版，面向使用 Cocos Creator 3.8.7、需要 AndroidX 的 Android 宿主。

## 适用场景

- 将 `GameActivity` 的父类由 `android.app.Activity` 改为 `androidx.appcompat.app.AppCompatActivity`，让宿主可以使用 `FragmentActivity` 和 AndroidX Lifecycle。
- 保留上游的 `GameControllerManager.terminate()V` 和 `GameControllerThread.terminate()V`。旧版 JAR 如果缺少这些方法，引擎在销毁页面时通过 JNI 调用可能抛出 `NoSuchMethodError`。
- 仅包含 Java 类。宿主负责提供 AppCompat、游戏资源、Cocos Java 层与配套的原生库。升级 Creator 时应重新对照引擎的 JNI 接口。

## 接入

将下载的文件放到负责打包 Cocos 引擎的 Android 模块的 `libs/game-sdk.jar`。移除原来对同名 JAR 的引用。若使用 `fileTree` 引入引擎依赖，先排除原版再显式引入本文件。宿主已集成含此 JAR 的引擎 AAR 时，无需再次添加。

以下示例适用于 Android Library 模块，`engineLibs` 指向原引擎的 Java 依赖目录。AppCompat 的测试版本为 1.6.1。

```groovy
dependencies {
    api fileTree(dir: engineLibs, include: ['*.jar'], exclude: ['game-sdk.jar'])
    api files('libs/game-sdk.jar')
    api 'androidx.appcompat:appcompat:1.6.1'
}
```

启用 `android.useAndroidX=true`，游戏 Activity 使用兼容 AppCompat 的主题。启用 R8 的项目需要保留引擎通过 JNI 访问的类名与方法签名。检查最终 APK 里的方法，避免只检查编译前的 JAR。

## 从源码编译

使用 JDK 17、Android SDK Platform 33、Gradle Wrapper 8.0.2 和 Android Gradle Plugin 8.0.2。设置 `ANDROID_HOME` 或在 `local.properties` 中配置 `sdk.dir`。在仓库根目录运行以下 PowerShell 命令。

```powershell
.\gradlew.bat :lib-game-sdk:exportGameSdk
if ($LASTEXITCODE -ne 0) { throw 'SDK build failed' }
$jar = 'lib-game-sdk/build/outputs/sdk/game-sdk.jar'
Get-FileHash $jar -Algorithm SHA256
javap -classpath $jar com.google.androidgamesdk.GameActivity com.google.android.games.paddleboat.GameControllerManager com.google.android.games.paddleboat.GameControllerThread |
    Select-String 'extends androidx.appcompat.app.AppCompatActivity|public void terminate'
```

macOS 或 Linux 可运行 `sh gradlew :lib-game-sdk:exportGameSdk`。任务会从 Release AAR 中取出完整的 `classes.jar`，保存为 `lib-game-sdk/build/outputs/sdk/game-sdk.jar`。构建不会自动覆盖 `dist` 中的发布文件。

## v3.8.7-appcompat.1 校验与验证范围

`game-sdk.jar` 的 SHA-256 为 `91447c3c8971a3f3c7d374c23684a17b9d72678591ee73da024f99258be5b325`。

- 与 Creator 3.8.7 自带 JAR 比对，16 个类中只有 `GameActivity` 不同。核对了 Release APK 中的 AppCompat 继承关系和两个公开的无参 `void terminate()` 实例方法。
- Android 13 模拟器通过 JNI 调用手柄销毁方法，确认线程退出。Android 15 ARM64 真机两次完成游戏页退后台、销毁、重新进入，进程保持不变。
- 已知限制：在宿主强制清空任务并立即重启时，曾出现新旧页面重叠、Paddleboat 重复初始化及进程退出。使用方应避免并行初始化两份引擎。本版未解决该场景。

## 源码来源

上游记录的 Google 源码为 [Android Games SDK](https://android.googlesource.com/platform/frameworks/opt/gamesdk/+/551ee6b30de541fabceb8424abfb3818b5037283)，分支 `android-games-sdk-release`。Cocos 对原生部分的适配见 [cocos-engine-external](https://github.com/cocos/cocos-engine-external)。本仓库的 JAR 构建使用 `GameActivity`、`GameController` 和 `src/extras` 下的 Java 源码。
