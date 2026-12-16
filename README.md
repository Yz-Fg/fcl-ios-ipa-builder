# fcl-ios-ipa-builder

用 GitHub Actions 在 macOS 上打包 iOS / iPadOS 版 Minecraft Java 版启动器 IPA。

## 背景

- **FCL（Fold Craft Launcher）** 已在 GitHub 开源：<https://github.com/FCL-Team/FoldCraftLauncher>，GPL-3.0。
- FCL 的架构是「HMCL 核心（版本解析/依赖下载/账号认证/模组管理） + Pojav/Amethyst 后端（JVM 启动 + 图形/输入桥接）」，UI 是 Android 原生（Java/Kotlin），**没有官方 iOS 版**。
- 后端项目 **Amethyst-iOS**（原 PojavLauncher iOS 的续作）同样是 GPL-3.0 开源：<https://github.com/AngelAuraMC/Amethyst-iOS>。它就是 FCL 后端在 iOS 上的对应实现，因此本仓库直接构建它，而不是重写一套 FCL UI。

## 两条流水线

1. `Build Amethyst iOS IPA from source`（`build-ipa.yml`）
   在 GitHub 官方 `macos-14` runner 上完整编译：拉取源码与子模块 → 安装 cmake/ldid → JDK 8 编译 Java 层 → 下载 iOS 版 JRE 8/17/21/25 → 生成 payload → `ldid` 伪签名 → 打包 `.ipa` 与 `.tipa`（TrollStore 自动 JIT 版）。
2. `Fetch upstream Amethyst iOS IPA`（`fetch-upstream-ipa.yml`）
   如果源码编译受上游依赖影响失败，这条流水线直接从 Amethyst-iOS 官方 Actions 拉最新 nightly IPA 并转存到本仓库，作为兜底。

运行方式：进入 Actions 页 → 选择流水线 → **Run workflow** → 结束后在本次运行的 Artifacts 里下载 zip，解压得到 IPA。

## 关于 JIT（必读）

**需要 JIT。** Minecraft Java 版依靠 JVM 即时编译达到可玩帧率；iOS 默认禁止应用 JIT，未开启时通常只有个位数 FPS 甚至黑屏/崩溃。iOS 上 JIT 的可行路径：

| 方式 | 是否需电脑 | JIT 自动开启 | 说明 |
| --- | --- | --- | --- |
| TrollStore（`.tipa`） | 否 | 是 | 仅支持特定 iOS 版本，永久签名、内存限制更宽松，官方推荐 |
| AltStore / AltServer | 是（首次及刷新签名） | 是（AltServer 在局域网内运行时） | 通用方案 |
| SideStore | 否（首次配对需电脑） | 否 | 需配合 StikDebug/Jitterbug 等挂调试器 |
| 越狱 | 否 | 是 | 不推荐用于日常设备 |

用企业分发证书/普通分发证书签的包不支持本项目所需的 `get-task-allow` 权限，无法启用 JIT。

## 许可

源码来自 Amethyst-iOS，GPL-3.0。请遵守其许可条款；本仓库仅提供自动化构建配置，不分发任何 Minecraft 游戏本体。
