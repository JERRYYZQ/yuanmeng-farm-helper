# 元梦农场助手（元梦之星 · 星宝农场 / 奇迹农场 自动收菜）

> 在游戏里自己录一遍操作 → 助手记住你的点击 / 划屏 / 摇杆手势 → 之后按你设的定时自动回放。
>
> 支持 **安卓手机 · 平板（单 APK）** 和 **Windows 电脑（WinUI 3 / Win7 经典版）**，都自带运行环境，不需要装 Python、不需要电脑辅助、不需要 Shizuku。
>
> 作者：**Jerry** · 元梦之星 ID：**独钓万古** · GitHub 项目地址：[github.com/JERRYYZQ/yuanmeng-farm-helper](https://github.com/JERRYYZQ/yuanmeng-farm-helper)

## 🖼 界面预览

| 安卓版（任务页运行中） | WinUI 3 电脑版（深色） | Win7 经典版 |
|---|---|---|
| ![安卓版](docs/screenshots/phone-tasks-running.png) | ![WinUI 3 电脑版](docs/screenshots/winui3-run-dark.png) | ![Win7 版](docs/screenshots/win7-ui.png) |

## 📥 下载

到 [Releases 最新版本](../../releases/latest) 下载：

| 平台 | 文件 | 说明 |
|---|---|---|
| 安卓手机 / 平板 | [`yuanmeng-farm-helper-android-v1.44.apk`](../../releases/latest/download/yuanmeng-farm-helper-android-v1.44.apk) | 单 APK；新增「离开游戏自动暂停」（切出游戏/通知栏/来电自动停手、回游戏继续），低亮度挂机，支持小米澎湃 OS 超级岛上岛 |
| Windows 10 / 11（64 位，1809+） | [`yuanmeng-farm-helper-winui3-v2.4.zip`](../../releases/latest/download/yuanmeng-farm-helper-winui3-v2.4.zip) | WinUI 3 界面，解压双击 exe 即用（内置 Python 3.12）；v2.4 关于页链接改为项目地址 |
| Windows 7 / 32 位老电脑 | [`yuanmeng-farm-helper-win7-v1.2.zip`](../../releases/latest/download/yuanmeng-farm-helper-win7-v1.2.zip) | 经典界面，内置 Python 3.8（32 + 64 位），双击「元梦农场助手.bat」；v1.2 关于页链接改为项目地址 |
| 安卓源码 | [`yuanmeng-farm-helper-android-source-v1.44.zip`](../../releases/latest/download/yuanmeng-farm-helper-android-source-v1.44.zip) | Java 原生工程（不含签名密钥） |
| 电脑版源码 | [`yuanmeng-farm-helper-winui3-source-v2.4.zip`](../../releases/latest/download/yuanmeng-farm-helper-winui3-source-v2.4.zip) | WinUI 3 工程 + Python 后端 / 回放引擎源码 |

## 📖 详细说明

- [安卓版详细说明](docs/README-android.md)（录制、任务、定点 / 间隔、小米超级岛、平板适配说明）
- [WinUI 3 电脑版说明](docs/README-winui3.md)（界面与真实引擎、浇水排期、源码构建、在线更新）
- [Win7 经典版说明](docs/README-win7.md)

## ✨ 功能亮点

- **录制 → 回放**：不用记坐标、不用抓图，照着平时操作录一遍即可；支持划屏 / 摇杆拖动、备用路线，被宠物或植株挡住会自动重试 / 复位。
- **智能定时**：定点 = 每天到点只跑一次；间隔 = 每 N 分钟循环，互不干扰；定点时间用紧凑滚轮选择。
- **收花自动排下一轮**：收花成功后按「种下时刻 + 作物时长 − 浇水提前量」自动把下一次收花排到成熟时刻（8 / 16 / 32 小时作物实测数据），浇水后自动再提前。
- **一整套任务**：收花、浇水、动物、鱼、加工物、贵宾、小岛顾客预约（1/6/12/24 小时）、奇迹农场缤纷果坊整点窗口、星宝农场 ⇄ 星宝小岛 ⇄ 奇迹农场自动来回切换。
- **断网 / 掉线恢复**：网络波动后自动检测，画面停在掉线 / 登录界面时自动重新登录回农场。
- **离开游戏自动暂停（安卓 v1.44，默认开启）**：自动运行或测一遍时，当前前台不是《元梦之星》（切到微信/桌面、下拉通知栏、来电/通话、锁屏等）就立即停在当前步骤、不再盲点，暂停期间延时冻结；切回游戏后从停下的那一步继续。开着低亮度挂机时，离开游戏期间临时恢复亮度，回游戏后再压暗。只识别当前活动窗口，顶部横幅通知建议配合系统「勿扰模式」使用。
- **低亮度挂机（安卓 v1.43）**：自动运行时切到游戏后由 App 自己保持屏幕常亮并把背光压到最低（全透明、不拦触摸），脚本点击/拖动、挡路自检和断线重登检测都照常工作；回到本 App / 暂停 / 急停立即恢复亮度，不改系统亮度设置；不要同时开小米系统「游戏息屏挂机」。
- **关于与在线更新（三端统一）**：关于页展示作者 Jerry、元梦之星 ID 独钓万古、GitHub 项目地址 `github.com/JERRYYZQ/yuanmeng-farm-helper`（可点击，v1.42 / v2.4 / v1.2 起由个人主页改为项目地址）和声明；「检查更新」会查 GitHub 最新 Release，发现新版本弹窗并用浏览器打开新版下载链接（安卓自动检查 + 手动按钮；Windows 端在「更多设置 / 关于与更新」）。
- **安卓版细节**：单 APK；无障碍服务，不依赖电脑与 Shizuku；液态玻璃底栏 / 顶栏 / 侧栏真实折射；深色 / 浅色跟随系统；平板自适应布局（侧栏、悬浮底栏开关）；小米澎湃 OS 实况通知上岛。
- **电脑版细节**：WinUI 3 深色界面（运行页 / 任务页 / 浇水加速页 / 更多设置页）；回放时锁键鼠、画面自检防撞歪、失败重试；v2.2 起内置便携 Python，换电脑解压即用；v2.3 起设置页带作者 / 声明 / 在线更新。

## 📱 安卓版怎么用

1. 安装 APK，按引导开启「无障碍服务」「悬浮窗 / 显示在其他应用上层」等权限。
2. 在任务页点「录制」，按提示在游戏里正常操作，完成后点悬浮条停止。
3. 设置「间隔」或「定点」，点「开始执行」；切到后台也会按计划自动跑。
4. 小米手机 / 平板可在「更多设置」里打开超级岛上岛显示；需要省电防误触时，在「更多设置 → 低亮度挂机」打开开关（可先点「试一下低亮度」5 秒验证），之后自动运行并切到游戏时屏幕会保持常亮并压到最低亮度；「更多设置 → 离开游戏自动暂停（运行保护）」默认开启，切出游戏/通知栏/来电时自动暂停、切回游戏继续；「更多设置」最底部是「关于与更新」。

## 💻 电脑版怎么用

**WinUI 3 版（Windows 10 1809+ / Windows 11，64 位）**

1. 解压 zip，双击 `元梦农场助手.exe`，弹 UAC 点「是」（游戏 / 模拟器是管理员身份时需要同权限）。
2. 不需要装 Python、.NET 或 Windows App SDK，都已随包自带。
3. 「更多设置」页「关于」卡片里可看作者 / 声明、点 GitHub 项目地址；点「检查更新」查新版。

**Win7 经典版（Windows 7 及更老电脑）**

1. 解压 zip，双击 `元梦农场助手.bat`（自动选择 32 / 64 位运行时）。
2. 内置 Python 3.8.10 与 Pillow，解压就能录。
3. 窗口底部状态栏右侧有「关于与更新」按钮。

> 首次运行会在目录里自动生成 `farm_config.json`（21 个默认任务，全部未录制）；换设备 / 改分辨率 / 改缩放比例后请重新录制。

## 🗂 源码说明

- 安卓源码（`yuanmeng-farm-helper-android-source-v1.44.zip`）：`src/` 下 27 个 Java 类（`ForegroundGuard.java`：前台窗口识别 / 离开游戏保护；`Update.java`：作者信息 + 在线检查更新 + GitHub 项目地址；`DimHang.java`：低亮度挂机；另有 `Recorder`、`Engine`、`FarmAccessibilityService`、`LiquidGlassBar`、`GlassNavRail`、`SuperIsland`、`TimeWheelDialog` 等）、`res/`、`AndroidManifest.xml`、`build.ps1`（aapt2 → javac → d8 → apksigner 命令行构建）。
- 电脑版源码（`yuanmeng-farm-helper-winui3-source-v2.4.zip`）：`YmFarmUI/`（WinUI 3，.NET 10 + Windows App SDK 2.7.2，设置页含关于 + 在线更新 + 项目地址链接）、`farm_service.py`（WinUI 后端 IPC）、`farm_client.py`（tkinter 客户端 + 调度 + Win7 关于与更新）、`ym_farm_bot.py`（回放引擎）、测试脚本。

## ⚠️ 说明

- 录制存的是绝对屏幕坐标，换设备 / 改分辨率 / 改缩放比例后旧录制会失效，需要重新录。
- 游戏更新或活动变化可能导致某段录制失效，重新录制那条任务即可。
- 仅供学习交流与个人使用，请勿用于商业用途或违反游戏规则的行为。

## 📝 版本

- **安卓版 v1.44**（2026-12-31）：新增「离开游戏自动暂停（运行保护）」（默认开启）：自动运行/测一遍时切到其他 App、下拉通知栏、来电/通话或锁屏会自动停在当前步骤并冻结延时，不再盲点；切回游戏后从当前步骤继续（切回后等 600ms 稳定再发手势）；与低亮度挂机联动，离开游戏期间临时恢复亮度，回游戏再压暗。更多设置可开关。
- **安卓版 v1.43**（2026-12-31）：新增「低亮度挂机（省电 · 防误触）」：自动运行并切到游戏后保持屏幕常亮 + 背光压到最低，全透明悬浮窗不盖画面、不拦触摸，点击/拖动、挡路自检、断线重登检测照常工作；回到本 App / 暂停 / 急停立即恢复亮度（仅窗口级亮度覆盖，不改系统亮度设置）。
- **安卓版 v1.42**（2026-12-31）：关于页 GitHub 链接改为项目地址 `github.com/JERRYYZQ/yuanmeng-farm-helper`；关于与更新（作者 Jerry / 元梦之星 ID 独钓万古 / 声明 / 自动 + 手动检查更新）；收花后按下一轮成熟时刻自动排、定点 = 每天一次 / 间隔循环、滚轮定点选择器、小米超级岛、平板自适应。
- **WinUI 3 电脑版 v2.4**（2026-12-31）：设置页 GitHub 链接改为项目地址；作者 / 声明 / 检查更新（自动静默检查 + 弹窗去下载）；内置便携 Python 3.12、收花按成熟时刻自动排。
- **Win7 经典版 v1.2**（2026-12-31）：「关于与更新」弹窗 GitHub 链接改为项目地址；状态栏按钮手动检查更新；内置 Python 3.8.10 32/64 位运行时，支持 Win7。