# 元梦农场助手 · WinUI 3 电脑版（v2.6 · 真实引擎版）

用微软最新的 **WinUI 3（Windows App SDK 2.7.2）+ .NET 10** 做的电脑版界面，v2.1 起它不再是「界面预览」——背后直接连着原电脑版的真实回放引擎，**界面上的每个开关都会真正生效并写回 `farm_config.json`**。

## 它是怎么工作的

```
元梦农场助手.exe（WinUI 3 界面，管理员身份）
        ⇄  一行一条 JSON（标准输入 / 输出）
farm_service.py（Python 后端服务：把 farm_client.py 的 FarmClient 用隐藏窗口的方式跑起来）
        →  调度 / 录制键鼠钩子 / 回放 / 画面自检 / 浇水排期 / 整点窗口 / 断网重登 / 自动切换……
        →  读写同一个  farm_config.json  和  farm_bot.log
```

- 后端没有重写任何业务逻辑：`farm_service.py` 创建 `farm_client.FarmClient` 时把 tkinter 窗口隐藏（withdraw），继续用它的调度线程、钩子和回调；界面上的操作等于「替用户去改 FarmClient 自己的 Tk 变量并调用它原来的回调」，效果和点旧窗口上的控件完全一样。原来会弹 messagebox 的地方改成 alert 事件 → WinUI 顶部 InfoBar + 运行日志。
- 顶栏绿色胶囊：**WinUI 3 · 真实引擎** = 后端已连上；**WinUI 3 · 模拟预览** = 没找到 Python 或脚本（自动降级成内置模拟，只演示不操控）。

## 运行

1. 解压 `元梦农场助手_WinUI3电脑版_v2.6.zip`（zip 里就是 `publish_v26` 整个目录：exe、.NET 10 与 Windows App SDK 自包含运行时、`python\` 便携 Python 3.12 运行时（带 tkinter + Pillow）、`farm_service.py / farm_client.py / ym_farm_bot.py / countdown_ocr.py`）。
2. 双击 `元梦农场助手.exe`，弹 UAC 点「是」（游戏模拟器是管理员权限跑的，钩子/截屏也要同样权限，和旧版 `元梦农场助手.bat` 一样）。
3. **不用装任何东西**：v2.2 起 Python 随压缩包自带，exe 优先用同目录 `python\python.exe`；目标电脑不需要装 Python / .NET / WinUI，解压到任意目录双击就能录制、回放。只有你删掉了 `python` 文件夹时才会退回找系统 Python（`YMFARM_PYTHON` → `%LOCALAPPDATA%\Programs\Python\Python3*` → PATH），找不到用「模拟预览」。

**配置文件位置**：从 exe 目录一路往上找 `farm_config.json`（所以解压到项目里、或项目下任意子目录都能接上原配置）；找不到再去 `文档\豆包\chats` 下找最近改过的 `farm_config.json`。也可以用环境变量 `YMFARM_CFG` 指定。

## 界面与功能（全部走真实引擎）

**运行页**
- 状态大卡片：未运行 / 运行中（下一次【任务】HH:MM）/ 已暂停 / 录制中；开始自动运行、暂停/继续、急停（F9，全局有效——引擎自己也在监听 F9）。
- 回放与运行时段：回放速度 0.2~3.0x、每天运行时段（24:00 表示全天）。
- 农场切换：自动来回切换、现在游戏在哪个农场、回放时锁键鼠。
- 防撞歪自检：回放自检开关 + 失败重试 0~3 次。
- 特殊检测：缤纷果坊整点窗口（整点后前 N 分钟跑 1 次）、断网/波动恢复后自动重登。
- 运行日志：引擎的每一行日志实时滚动（同时写 `farm_bot.log`）；顶部 InfoBar 显示引擎警告（比如「没找到游戏」「还没录制」）。

**任务页**（按 星宝农场 / 星宝小岛 / 奇迹农场 / 切换·复位·断线重登 分组）
- 开关：启用/停用（非定时任务不参加定时，开关置灰）。
- 间隔（分钟）/ 每天定点（勾选 + 时间选择）：与旧版同一套规则——勾了定点 = 每天到点跑一次，间隔不生效；不勾 = 每 N 分钟循环，点开始先跑第一遍。
- 行尾按钮：
  - **录制**：未录制 → 确认弹窗 → 窗口自动最小化 → 3 秒内点一下游戏窗口 → 正常操作 → 按 F9 结束 → 窗口自动恢复并保存。已录制 → 弹窗可选「重新录主路线 / 加录备用路线（最多 2 条）/ 取消」。
  - **测一遍**：只回放一次，不改定时和浇水进度。
  - **清空**：确认后清掉主路线和全部备用路线。
- 状态胶囊（待命 / 下次 HH:MM / 主 N 步…）来自引擎的实时状态。

**自动排期页**（原「浇水」页）
- 作物总时长 8 / 16 / 32 小时 → 引擎按实测规则算出「每次缩短 / 水分维持 / 一轮次数 / 多久可收」并显示。
- 自动浇水循环开关、清零进度。
- **收动物自动排下一轮**（v2.5，默认关闭）：打开并选 8 / 16 / 32 小时动物后，自动运行【星宝农场-收动物】成功即把下一轮排到「收完时刻 + 实测间隔」——8 小时 → 5 小时 25 分、16 小时 → 10 小时 50 分、32 小时 → 21 小时 40 分；「测一遍」不改排期；切换档位按上次收完锚点立刻重算；关掉开关清掉锚点、恢复任务行自己的定点 / 间隔。卡片里显示实时状态与下一次收动物时间，任务行规则文字同步提示「收动物自动排」。
- **读倒计时自动排下一轮**（v2.6，默认关闭，钓鱼 / 收动物 / 收花 / 收加工物 / 收贵宾 / 小岛顾客 1·6·12·24 小时都适用）：不用手填固定时长，直接读游戏画面里的倒计时。
  - 用法：把任务**最后一次录制停到游戏里显示倒计时的那一帧** → 自动排期页「读倒计时自动排下一轮」卡片选任务与格式（时:分:秒 / 分:秒 / 时:分 / 天 时:分:秒 / 天 时:分 / 天 时）→ 点「截屏校准」→ 4 秒后自动截两帧，在截屏上**按住倒计时文字拖一个框**圈住它 → 点「识别预览」确认两帧读数正常（系统会校验两帧的秒数差与真实间隔是否吻合，防止框错/格式选错）→「保存并启用」。
  - 运行时：每次**自动运行成功**后等约 0.7 秒连截两帧分别 OCR；带秒的格式要求两帧差值符合真实时间（±3 秒内），然后把下一轮排到 `第 2 帧时刻 + 读数 + 2.5 秒` 的绝对时刻；只到分钟的格式额外多留 1 分钟（`第 2 帧时刻 + 读数×60 + 65 秒`），保证成熟后再跑。装备 / 农场加成把时长缩短了照样准，因为读的是游戏里实际倒计时。
  - 失败兜底：读不出来或两帧对不上（最多试 2 次）只记日志并**回退任务行原来的定点 / 间隔**，不影响这次自动运行；「测一遍」不改排期；关掉开关恢复任务行定时。
  - 优先级：读倒计时锚点 > 收动物锚点 > 水成熟锚点 > 任务行定点 / 间隔。
  - 底层：Python 侧 `farm_client.py`（Win7 经典版 v1.4 同款）+ `countdown_ocr.py`（纯 Pillow OCR：多掩膜二值化 + 24×32 字形模板匹配，支持中文单位「天/时/分/秒」和 `:` 分隔，不依赖 tesseract）；`farm_service.py` hello 升到 2.6，新增 `set_countdown / set_countdown_sel / countdown_calibrate` 命令与 `countdown` 状态。
- **不勾循环（默认模式）= 和手机版 v1.40 一样「收花后自动按下一轮成熟时刻排」**：每次自动收花成功（种下+第 1 次水）→ 收花定点自动改成 `种下 + 作物时长 − 1 次提前量`（16h：10:00 收完 → 00:14，自动勾定点）、下次收花直接排在那个绝对成熟时刻（跨天/32h 也准）；录了浇水 → 水干自动浇第 2 次，浇完成熟时刻再提前 1h46m（16h → 22:28 收），一轮最多提前到上限。浇水没录/没启用 → 只按 14h14m 收。手动改收花定点会清掉本轮进度；「清零进度」忘掉本轮进度、定点保持当前显示。
- 手动种的：本轮种下时间 + 已浇次数 → 「按这个时间计时」/「撤销」。
- 状态胶囊（已提前 / 上限 / 等收花后计时）为引擎原文；收花行状态会跟着显示「下次 … 后（定点 HH:MM）」= 本轮成熟时刻。

**更多设置页**：外观（跟随系统/浅色/深色）、关于（作者：Jerry · 元梦之星 ID：独钓万古 · GitHub 项目地址 `github.com/JERRYYZQ/yuanmeng-farm-helper` 可点击打开 · 声明「仅供学习交流与个人使用，请勿用于商业用途或违反游戏规则的行为。」）、**检查更新**（进入设置页自动静默检查一次 + 「检查更新」按钮；发现新版本弹窗提示并「去下载」用浏览器打开 GitHub Release 的新版压缩包；失败时可「打开发布页」手动查看）、配置文件路径、引擎连接信息。

## 顺带修的一个小问题

以前开着脚本但没开游戏时，调度每 0.25 秒就重复写一行「没找到游戏窗口。」刷屏；现在 `farm_client.py` 会照常把该任务排到下一次（至少隔 1 分钟）再试。

## 收花自动排成熟时刻（后补，纯引擎改动，不用重装 exe）

`farm_client.py` 默认模式（不勾「自动浇水循环」）改为：收花成功 → `_restore_after_harvest()` 按 `t0 + T − A` 写回收花定点并排绝对时刻；浇水有效 → `_apply_water_advance()` 按 `t0 + T − stage×A` 再提前并排绝对时刻；开始/继续 → `_compute_due_on_start()` 按存的 t0/stage 接上；`_after_run` 用 `_water_harvest_due` 绝对时间覆盖「定点+间隔」语义（到点被中断 → 1 分钟后再试）。回归测试：`winui/test_water_maturity.py`（7 组全过）。

## 换电脑解压即用（v2.2：自带便携 Python）

- 压缩包里多了 `python\` 文件夹（Python 3.12.10 精简运行时 ≈53 MB：标准库 + tkinter/Tcl-Tk + Pillow 13，不带 torch 等无关大包），`Backend.cs → FindPython()` 第一优先就是同目录 `python\python.exe`，所以换电脑**不用装 Python、.NET、Windows App SDK**。
- 除了 Python，录制/回放还需要：**管理员权限**（exe 自己弹 UAC）；Windows 10 19041+ x64；游戏窗口标题含「元梦之星」。
- 新电脑第一次是全新的 `farm_config.json`（自动生成 21 个默认任务，全部未录制），直接逐行点「录制」即可；想继承旧电脑的设置，把旧电脑的 `farm_config.json` 放到 exe 同一目录。
- 录制存的是绝对屏幕坐标，换电脑/换分辨率/换缩放比例后旧录制要重录。
- 验证：便携 Python 整个拷到别的目录后 `python.exe` 仍能 `import tkinter, PIL.ImageGrab`、建 Tk 窗口、截屏（prefix 指向自身目录，可重定位）；新的 `元梦农场助手.exe` 在脱离原环境的临时目录启动后，后端 `hello` 返回的 `python`/`script` 路径均指向包内。

## 源码与构建

源码：`winui/YmFarmUI/`（`AppState.cs` 状态与后端映射、`Backend.cs` 进程 + JSON 行管道、`Models.cs`、`Pages/*.xaml`、`Styles/Theme.xaml`）；后端：项目根 `farm_service.py`；自测：`winui/test_service.py`（临时配置副本，不碰真实配置，18 项全过）；UIA 辅助：`winui/uia.ps1`。

```powershell
# 需要 .NET 10 SDK（本次装在 C:\Users\98023\dotnet）
& C:\Users\98023\dotnet\dotnet.exe publish -c Release -r win-x64 --self-contained true -p:Platform=x64 -o ..\publish
# 发布后把 farm_service.py / farm_client.py / ym_farm_bot.py / countdown_ocr.py 拷进 publish 目录
```

调试参数：`--page=run|tasks|water|settings`、`--theme=light|dark`、`--no-elevate`（不提权，调试用）。

## 在线更新怎么实现的（v2.3，v2.6 更新版本号）

- 不依赖 `api.github.com`（匿名访问会被限流）：先 GET `https://github.com/JERRYYZQ/yuanmeng-farm-helper/releases/latest`，不跟随跳转，从 302 Location 里取最新 tag；再抓 `releases/expanded_assets/<tag>` 页面，从附件链接里按 `yuanmeng-farm-helper-winui3-v<版本>.zip` 找最高版本，与当前 `2.6` 按数字段比较。
- GitHub 项目地址：`https://github.com/JERRYYZQ/yuanmeng-farm-helper`（v2.4 起关于页链接也指向项目地址，不再是个人主页）。
- 走系统代理（Windows 的 Internet 选项 / 环境变量代理），本机 Clash 代理 `127.0.0.1:7890` 下实测自动检查返回「已是最新版本 v2.6」。
- 发布新版只需在 GitHub 新 Release 上传 `yuanmeng-farm-helper-winui3-v<版本>.zip` 附件，三端（安卓 / WinUI 3 / Win7）都会自动发现。

## 版本

v2.6 · WinUI 3 · Windows App SDK 2.7.2 · .NET 10 · Mica 云母 · 真实回放引擎（farm_service.py + farm_client.py）· 自带便携 Python（解压即用）· 关于页 + 在线更新（GitHub 项目地址）· 读游戏倒计时自动排下一轮。
