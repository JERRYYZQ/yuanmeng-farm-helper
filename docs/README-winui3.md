# 元梦农场助手 · WinUI 3 电脑版（v3.11 · 真实引擎版）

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

1. 解压 `元梦农场助手_WinUI3电脑版_v3.11.zip`（zip 里就是 `publish_v311` 整个目录：exe、.NET 10 与 Windows App SDK 自包含运行时、`python\` 便携 Python 3.12 运行时（带 tkinter + Pillow）、`farm_service.py / farm_client.py / ym_farm_bot.py / countdown_ocr.py / guofang_ocr.py / guofang_panel.py`）。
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
  - 用法：把任务**最后一次录制停到游戏里显示倒计时的那一帧** → 自动排期页「读倒计时自动排下一轮」卡片选任务与格式（时:分:秒 / 分:秒 / 时:分 / 成熟时刻 时:分 / 成熟时刻 时:分:秒 / 天 时:分:秒 / 天 时:分 / 天 时）→ 点「截屏校准」→ 4 秒后自动截两帧，在截屏上**拖框圈住倒计时那一块**（只框数字行或框整张卡片都行，v2.7 起会自动在框内找倒计时小行；紫框下方显示实际读到的小行放大图）→ 点「识别预览」确认两帧读数正常（预览里的「= 20分57秒」就是实际排期时长；倒计时格式会校验两帧的秒数差与真实间隔是否吻合；成熟时刻格式要求两帧读数完全相同；游戏显示 `0:56` 这种「几点成熟」就选「成熟时刻 时:分」，预览显示 `0:56（= 0点56分）`）→「保存并启用」。
  - 运行时：每次**自动运行成功**后等约 0.7 秒连截两帧分别 OCR；带秒的格式要求两帧差值符合真实时间（±3 秒内），然后把下一轮排到 `第 2 帧时刻 + 读数 + 80 秒` 的绝对时刻（含鱼塘成熟后约 1 分钟倒计时 + 20 秒缓冲）；只到分钟的格式额外多留 140 秒（`第 2 帧时刻 + 读数 + 140 秒`，60 秒取整误差 + 80 秒延迟余量），保证成熟后再跑。装备 / 农场加成把时长缩短了照样准，因为读的是游戏里实际倒计时。
  - 失败兜底：读不出来或两帧对不上（最多试 2 次）只记日志并**回退任务行原来的定点 / 间隔**，不影响这次自动运行；「测一遍」不改排期；关掉开关恢复任务行定时。
  - 优先级：读倒计时锚点 > 收动物锚点 > 水成熟锚点 > 任务行定点 / 间隔。
  - 底层：Python 侧 `farm_client.py`（Win7 经典版 v2.1 同款）+ `countdown_ocr.py`（纯 Pillow OCR：多掩膜二值化 + 24×32 字形模板匹配，支持中文单位「天/时/分/秒」和 `:` 分隔，不依赖 tesseract）；`farm_service.py` hello 升到 3.3，新增 `set_countdown / set_countdown_sel / countdown_calibrate` 命令与 `countdown` 状态。
  - **v2.7 修复（宽松框选自动定位 + 时长语义）**：真实游戏白底卡片橙字「20:57成熟」框住整张卡片时会报「没切出数字」；现在大框识别失败后会在框内用局部对比度 + 26/60 双阈值找文字行候选，自动缩小到倒计时小行再识别（第 2 帧带上第 1 帧定位结果提速），`Duration_text` 预览会同时显示「读出的数字 = 实际时长」，并提示「时:分」会把 20:57 当成 20小时57分；默认用「时:分:秒」最稳。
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

## 在线更新怎么实现的（v2.3，v3.2 更新版本号）

- 不依赖 `api.github.com`（匿名访问会被限流）：先 GET `https://github.com/JERRYYZQ/yuanmeng-farm-helper/releases/latest`，不跟随跳转，从 302 Location 里取最新 tag；再抓 `releases/expanded_assets/<tag>` 页面，从附件链接里按 `yuanmeng-farm-helper-winui3-v<版本>.zip` 找最高版本，与当前 `3.3` 按数字段比较。
- GitHub 项目地址：`https://github.com/JERRYYZQ/yuanmeng-farm-helper`（v2.4 起关于页链接也指向项目地址，不再是个人主页）。
- 走系统代理（Windows 的 Internet 选项 / 环境变量代理），本机 Clash 代理 `127.0.0.1:7890` 下实测自动检查返回「已是最新版本 v3.3」。
- 发布新版只需在 GitHub 新 Release 上传 `yuanmeng-farm-helper-winui3-v<版本>.zip` 附件，三端（安卓 / WinUI 3 / Win7）都会自动发现。

## v2.8：修复真机「22:41成熟」被读成 17:00 / 0:41（与安卓 v1.48 / Win7 v1.6 同步）

- 问题：真机截图白底卡片橙字 `22:41成熟`（格式选「时:分」）曾识别成 `17:00（= 1天17小时）` 或只剩 `0:41`，排期时间随之错位。
- 修复：
  - 行候选优先用水平投影定位整行文字带，跳过卡片左右竖边框与上下横边框；连通域候选的细长比放宽到 14，避免整行数字被边框切开。
  - 每个候选按「原框 → 内缩 5% → 左右各放宽 25% / 上下各放宽 15%（不超出用户原 ROI）」三级补救重试，原框成功即停；已成功框按重叠面积 > 50% 去重，最终取置信度最高者。
  - 安卓端另适配系统字体与游戏圆体差异：数字相似度门槛 0.74 → 0.62，数字个数得分 0.03 → 0.05，避免只读到 `41` 的残缺结果反超完整读数；电脑版沿用同一套完整读数优先策略。
- 验证：安卓 17 模拟器对真机 3008×1880 截图 3 组 ROI 均读出 `22:41 = 81660 秒`（14 项自测全 PASS）；电脑版 Python 回归（白底橙字、深色 HUD、中文单位、手机小字、hint 流程）全过；`test_service.py` 18 项全过，hello 协议版本 2.8。
- 版本：WinUI 3 v2.8 / `farm_service.py` 协议 2.8 / 安卓 v1.48（versionCode 49）/ Win7 v1.6。

## v2.9：修复整张大框选时误读 0:08（与安卓 v1.49 / Win7 v1.7 同步）

- 问题：真机截屏校准 `时:分` 场景框了整张鱼饵卡片（大 ROI），卡片底部橙字是 `23:47成熟`，结果却显示两帧 `0:08（= 8分）`，预览条显示的是整块大 ROI。
- 根因：`countdown_ocr.py::recognize_timer`（以及安卓 `CountdownOcr.recognize`）只要整块 ROI 识别成功就立即返回，不再走 `_line_candidates` / `lineCandidates`；大 ROI 混入卡片、水面、按钮后，整块 Otsu 掩膜碰巧拼出 `0:08`（score≈0.84）。
- 修复：整块读数不再早退，只作为候选之一；始终扫描框内文字行候选，整块与所有候选按 score 统一比较，真机 `23:47` 行候选 score≈1.03（安卓≈1.14）胜出，`sub_roi` 自动缩到真正那一行（`auto_located=true`）。仅真正胜出且 score ≥ 0.95 的框才记入重叠去重，避免低分误读占住整张卡片范围挡掉正确行。
- 验证：新真机截图大 ROI 裁剪（1040×820 模拟全分辨率）修复前整块 0:08，修复后 Python 与 Android 17 模拟器均读出 `23:47 = 85620 秒`；原 `22:41` 三组 ROI、5 组合成图、真机缩略图 / 放大图 / `hint_roi` 两帧流程、`test_service.py` 18 项全过；WinUI v2.9 自包含发布包实机启动正常（界面左下显示 v2.9，连接真实引擎 2.9）。
- 版本：WinUI 3 v2.9 / `farm_service.py` 协议 2.9 / 安卓 v1.49（versionCode 50）/ Win7 v1.7。

## v3.0：每天定点时间统一 00..23 + 「今天 / 明天」明确显示（与安卓 v1.50 / Win7 v1.8 同步）

- 问题：0 点小时在旧版里会显示成 `24:xx`，同时「下次」当天只写 `HH:mm` 不写「今天」，用户选 0 点 20 分时无法判断排的是今天还是明天。
- 修复：WinUI 时间选择仍是原生 24 小时制 `TimePicker`（`ClockIdentifier="24HourClock"`，小时 0..23）；规则行按 `HH:mm` 显示 `00:20`；`AppState.NextSlot` 对当前整分用 `>=`，`FmtDayClock` 当天明确写「今天 HH:mm」、次日「明天 HH:mm」、后天「后天 HH:mm」；后端 `farm_service._set_at` 只接收 00..23（旧端 `24:00` 兼容归一为 `00:00`），`farm_client` 的时/分下拉同步 00~23，0 点存 `00:MM`。设置页与侧栏版本文字统一 v3.0，`farm_service.py` hello 协议 3.0。
- 语义：定点 = 每天该时刻只跑一次；选的时间今天还没到 → 今天执行；已经过了（哪怕只过 1 秒）→ 顺延到明天同一时刻，这是每天一次的既定语义。
- 验证：WinUI v3.0 自包含发布包实机启动正常（侧栏 v3.0，连接真实引擎 3.12.10）；后端协议实测 `set_at 00:00` → 配置 `00:00`、`set_at 00:20` → `00:20`、旧值 `24:00` → `00:00`；任务页规则行显示 `每天定点：08:00 跑一次（间隔不生效）`。

## v3.3：截图 OCR 加字形孔洞拓扑罚分，修复 `03:11` 误读成 `8:11`（与安卓 v1.53 / Win7 v2.1 同步）

- 问题：真机成熟时刻 `03:11 成熟` 被读成 `8:11`，下一轮排到 `今天 08:13`。游戏圆体 `3`（0 孔）与系统模板 `8`（2 孔）的像素 Jaccard 只差 0.02~0.04，字体模板一变就翻转；另外 Python 侧数字门槛 0.74 偏严，圆体 `1` 的相似度只有 0.70~0.73 会被当噪声丢掉（如 `22:41`→`22:04`、`10:49:30`→`0:49:30`）。
- 修复：`countdown_ocr.py` 新增 `HOLE_PENALTY=0.20`、`HOLE_MIN_AREA=6`，在 24×32 字形掩膜上先把与画布边界连通的背景泛洪掉，再统计面积 ≥6 的封闭背景块作为孔洞数；数字/单位模板打分改为 `Jaccard(obs,tpl) − 0.20 × |holes(obs)−holes(tpl)|`，模板与观测字形复用同一函数。数字阈值 0.74→0.62（与安卓一致），每个数字的完整读数权重 0.03→0.05。
- 验证：跨字体基准（模板只保留安卓 8 套系统字体，测未参与建模板的字体，40px + JPEG80）圆体 `方正兰亭圆简体_中粗` 12/17→17/17；`seguisb / calibrib / gadugib / ebrimabd / ariblk / 方正兰亭圆准` 全部 17/17；全模板 Windows 下 `Deng.ttf / bahnschrift.ttf / Dengl.ttf` 16~17/17；`03:11` 真机截图 `groups=[03,11]`、`22:41` 三组 ROI 回归通过。
- 版本：`farm_client.APP_VERSION = 2.1`、`farm_service.py` hello 协议 `3.3`、WinUI 版本 `v3.3`。

## v3.2：新增成熟时刻（钟点）格式，自动按 `0点56分` 排下一轮（与安卓 v1.52 / Win7 v2.0 同步）

- 问题：游戏鱼塘/任务界面显示的是**成熟钟点**（例如 `0:56` 表示 0 点 56 分）而不是剩余时长；旧版只有倒计时格式，把 `0:56` 当成 56 分钟，排期完全不对。
- 修复：`countdown_ocr.py` 新增 `ckhm`「成熟时刻 时:分」、`ckhms`「成熟时刻 时:分:秒」格式（`FORMAT_ORDER` 同步加入，下拉可选）。`ckhm` 把 `0:56` 解析为当天 0 点起的 3360 秒，`describe_value` 显示 `0点56分`；`24:01` 报小时越界（0~23）、只读到分钟报「成熟时刻要读完整（如 0:56）」；`cn_text` 写入「成熟时刻」标识。
- 排期：`farm_client.next_clock_ts(tod_sec, now_ts, grace_sec)` = 本地当天 0 点时间戳 + 钟点秒数 + 余量，若 `<= now` 则 `+86400` 顺延明天；`_cd_after_task` 的成熟时刻分支要求两帧读数完全一致（`s1 == s2`，钟点固定不递减；画面若递减应改选倒计时格式），`ckhm` 余量 140 秒（60 秒分钟取整 + 80 秒成熟后倒计时/缓冲）、`ckhms` 余量 80 秒。日志写「读到游戏成熟时刻 0:56（成熟时刻 时:分，0点56分）→ 下一轮自动排在 今天 00:58:20」。
- 界面/版本：WinUI 自动排期页格式下拉加入「成熟时刻 时:分 / 时:分:秒」，校准预览显示 `0:56（= 0点56分）`；`farm_client.APP_VERSION = 2.0`、`farm_service.py` hello 协议 `3.2`、WinUI 版本 `v3.2`。
- 验证：Python 合成图 `0:56` + `ckhm` 识别为 3360 秒（`= 0点56分`），`next_clock_ts` 在 00:08 / 00:57:21 都排到当天 00:58:20、00:58:20 起顺延次日；WinUI v3.2 自包含发布包启动正常（侧栏 v3.2、真实引擎 Python 3.12.10、后端 hello 3.2）；Win7 包内置 Python 3.8.10 导入 `farm_client.py` v2.0 通过。

## v3.1：修复读倒计时 `0:08` 排成 8 小时 + 鱼塘/定点延迟余量（与安卓 v1.51 / Win7 v1.9 同步）

- 问题一：定时 00:56 收鱼时，脚本 00:56:00 准点开跑，但鱼塘到成熟时间后实际还会再走约 1 分钟倒计时（另加结算延迟），导致第一次点击收不到。
- 问题二：00:56 收鱼结束后读倒计时 `0:08`（格式「时:分」= 8 分 = 480 秒），日志下一轮却排在今天 08:57（8 小时 01 分 04 秒后）；准备 1 小时鱼饵时明显不对。
- 根因：`farm_client._cd_after_task` 的非秒分支写 `next_ts = t2 + s2 * 60.0 + 65.0`，而 `s2` 已经是秒（`countdown_ocr` 的 `sec` = 480），又把 480 当分钟乘 60；安卓 `Countdown.afterAutoTask` 同分支写 `nextTs = t2 + s2 * 60000L + 65000L`，同一个重复换算 bug。扫描这次读到的 `0:08` 按「时:分」理解为 8 分是正确的（括号 `=8分` 没算错）。
- 修复：非秒分支改为按秒相加（PC `t2 + s2 + 140`、安卓 `t2 + s2*1000L + 140000L`）；带秒分支 PC `+80.0` 秒、安卓 `+80000L` 毫秒；`_next_slot` / `Engine.nextSlot` 的每天定点锚点统一 +80 秒（1 分 20 秒 = 鱼塘成熟后 1 分钟倒计时 + 20 秒缓冲）；任务行规则、选时 toast 与日志写明延迟。WinUI v3.1 侧栏/设置页版本号、`farm_service.py` hello 协议同步 3.1。
- 验证：Python 逻辑测试 `00:56` 定点 → 今天 00:57:20 触发、00:57:21 起顺延明天；`0:08（时:分）` → 620 秒后（非 8 小时）；`0:08:29（时:分:秒）` → 589 秒后；WinUI v3.1 自包含发布包启动正常（侧栏 v3.1、后端 hello 3.1）；`test_service.py` 协议 11 项基础检查通过（start 项因测试配置无录制步骤未进入运行，与本次改动无关）。
- 说明：如果游戏鱼塘画面实际显示的不是 `0:08` 而是接近 1 小时，那属于 OCR 读错，不是本次换算 bug；需要拿当时游戏倒计时原图再校准/复核。

## v3.4：三端同步卡片三色复核 + 五任务未收成重收 + OCR 置信门槛（与安卓 v1.61 / Win7 v2.2 同步）

- `countdown_ocr.py`：新增 `fish_card_features` / `looks_like_fish_bait_count` / `looks_like_fish_no_card`——整行白底≥0.30 且左半深色≥0.12、橙色≤0.015 才是「可钓次数卡」；整行白底<0.10 判「无白卡」；24 张真机裁剪帧离线验证全对（可钓次数 3/3、无白卡 2/2、正常时间 11/11）。
- `farm_client.py`：`_cd_after_task` 在 OCR 前先判鱼塘卡片三色特征，`_last_uncollected_why` 记 `bait`/`nocard`；OCR 两帧 `score≥0.95` 才采纳；成功后把实际读到数字的 `sub_roi` 存进 `hint_roi`（重新校准清掉旧值），下次优先只看这一小行。`_run_verified` 增加后段续走：过半且只剩 1~5 步时自检对不上 → 按录制坐标续走收尾并标记 `_completion_uncertain`；`_play_worker` 对收花/收动物/收鱼/收加工物/收贵宾统一：不确定完成或鱼卡片强证据 + 读不到下一轮时间 → 不算完成、8 秒后从第 1 步重收，连续 3 次歇 10 分钟；`_after_run` 后重新应用刚读出的倒计时锚点，读数优先生效。`APP_VERSION = 2.2`。
- `ym_farm_bot.py`：点击前自检最多看 3 帧（0/120/320ms），落在 `[VP_THRESHOLD-0.04, VP_THRESHOLD)` 再等 300ms 补看一帧；日志相似度改 3 位小数并显示阈值。
- `farm_service.py`：后端 hello 协议 `3.4`；`AppState.cs`、`MainWindow.xaml` 侧栏、`SettingsPage.xaml(.cs)` 的界面版本与在线更新当前版本号统一为 `3.4`（`v3.4 · WinUI 3`）。
- 验证：Python 行为测试 `_run_verified` 第 13/17 步自检失败自动续走 5 步并标记不确定完成；`_play_worker` 连续 3 次 8 秒重试后转 10 分钟并清零、第 4 次成功读到时间后恢复 `_after_run` 并按锚点排 3600 秒；真机帧 `_cd_after_task` 测试 bait/nocard/17:34 成功排期全通过；WinUI 3 自包含发布启动成功，`farm_service.py` hello 返回 `version: 3.4`。

## v3.5：修复自动排期页下拉框点不了 + 自适应排期布局 + 窗口 DPI 缩放

**问题**：自动排期页的「目标任务」「读数格式」下拉框刚展开就弹回、选项点了不生效；在 125% / 150% 系统缩放下右侧控件还会被挤出窗口。

**根因**：
1. `farm_service.py` 的 `snapshot()` 含每次都会变的 `server_time = time.time()`，`pump_state()` 每 200ms 比较整段 JSON，导致约 5Hz 无条件推送 `state`。
2. `AppState.ApplyState()` 每个 state 末尾无条件 `RaiseAllExplicit()`；`RaiseCd()` 无条件通知 `CountdownTasks / CountdownFmtLabels / CountdownTaskIndex / CountdownFmtIndex / CountdownEnabled / CountdownStatus`。`CountdownFmtLabels` 每次 `.ToList()` 生成新列表，`ApplyCountdownJson()` 每次用后端数组替换 `_cdTasks` 并用后端旧 `sel` 覆盖本地 `_cdSel`。WinUI 的 x:Bind 每次收到通知都会重新设置 ComboBox 的 `ItemsSource` 和 `SelectedIndex`，下拉弹层刚展开就被重置/回弹。
3. `WaterPage.xaml` 倒计时设置区把「目标任务 230 + 读数格式 210 + ToggleSwitch + 截屏校准按钮」放在固定横向 StackPanel；`MainWindow.xaml.cs` 直接用物理像素计算窗口大小，未按 DPI 换算，在高缩放下窗口实际 DIP 偏窄，右侧控件溢出。

**实现**：
- `farm_service.py`：新增 `state_change_key(snap)`（复制 snapshot 后 `pop("server_time")` 再 `json.dumps(sort_keys=True)`），`pump_state()` 只在该 key 变化时才 emit `state`。
- `AppState.cs`：倒计时状态增加稳定缓存与通知签名（`_cdFmtLabelsView / _cdFmtViewSig / _cdRaisedTaskSig / _cdRaisedFmtSig / _cdRaisedTaskIndexKey / _cdRaisedFmtIndexKey / _cdRaisedEnabledKey / _cdRaisedStatus / _cdRaisedCalibrating`）；`CountdownFmtLabels` 走 `EnsureCdFmtView()` 缓存；`ApplyCountdownJson()` 对 `task_names / fmt_order / fmt_labels` 先比较内容，真变化才替换 List；`RaiseCd()` 按属性签名只通知真正变化的项，任务行规则变化（`_cdSig`）才刷新任务行；新增本地操作 pending 保护（`_pendCdSel / _pendCdFmtTask / _pendCdFmt / _pendCdEnTask / _pendCdEnVal`，3 秒超时），pending 期间忽略后端在途旧 `sel / fmt / enabled` 与旧排期字段，后端确认或超时后恢复同步；`ClearCdPending()` 在 hello/fatal/bye 调用；`ApplyState()` 不再末尾 `RaiseAllExplicit()`，按 `SettingsStateSig / WaterStateSig / AnimalStateSig` 变化通知，`HeroSub` 仅 `next_name / next_due / current_task` 变化时刷新；`RaiseAnimal()` / `RaiseWater()` 去掉无条件索引通知；构造函数先 `EnsureCdFmtView()`；新增 `RaiseSettingsExplicit()`。
- `Models.cs`：`TaskItem.ApplyFromBackend()` 改为返回 `bool`，先比较新旧字段（含 `_isNonTimed`），有变化才赋值并 `RaiseComputed()`。
- `Pages/WaterPage.xaml`：排期设置区改为自适应 Grid——第一行两列等宽 ComboBox（`目标任务`、`读数格式`，`MinWidth=180`、`Stretch`），第二行左侧「开启倒计时排期」ToggleSwitch + 右侧「截屏校准」按钮；作物总时长行、收动物行改为 Auto 列 ComboBox + 星号列可换行文本；手动种的行改为 TimePicker 236 + 「已浇」ComboBox 100（第一行），「按这个时间计时」+「撤销」按钮（第二行）。
- `MainWindow.xaml.cs`：`GetDpiForWindow` 获取窗口 DPI，把 `WorkArea` 物理像素换算为 DIP 后再算最小尺寸（`minW=min(940,max(720,workWDip-16))`、`minH=min(640,max(520,workHDip-16))`）与默认尺寸（`wDip=min(1220,max(minWDip,workWDip-48))`、`hDip=min(940,max(minHDip,workHDip-48))`），`MoveAndResize` 与 `PreferredMinimumWidth/Height` 统一乘 DPI 缩放。
- 版本：`farm_service.py` hello 协议 3.5；`AppState.AppVersion`、`MainWindow.xaml` 侧栏、`SettingsPage.xaml(.cs)` 当前版本与在线更新当前版本统一为 3.5（`v3.5 · WinUI 3`）。

**验证**：
- 真实后端去重：启动 `farm_service.py` 3.3 秒输出 `hello_lines=1, state_lines_in_3.3s=2, total_lines=4`（修复前约 16 条 state / 3.3 秒）。
- 真实 WinUI 3.5 + 真实 `farm_service.py` 集成自测（监听 `PropertyChanged` 并真实切换选项）：连接成功；空闲 3 秒 `Tasks=0, FmtLabels=0, TaskIndex=0, FmtIndex=0, Enabled=0, Status=0`（修复前每项约 15 次/3 秒）；`sel` 从「星宝农场-收鱼」切到「星宝农场-收动物」`ok=True`、`raised: Tasks=0,FmtLabels=0,TaskIndex=1,FmtIndex=1,Enabled=1,Status=0`；`fmt` 从「时:分:秒」切到「成熟时刻 时:分」`ok=True`、`raised: Tasks=0,FmtLabels=0,TaskIndex=0,FmtIndex=1,Enabled=0,Status=0`；`enabled` 从 False 切到 True `ok=True`、`raised: Tasks=0,FmtLabels=0,TaskIndex=0,FmtIndex=0,Enabled=1,Status=1`；切回原任务后选择保留。
- WinUI 3.5 自包含发布（`publish_v35`）启动成功，截图 `shots/winui35_final.png` 确认侧栏 `v3.5 · Windows App SDK 2.7`、顶栏「WinUI 3 · 真实引擎」、后端已连接（Python 3.12.10）。
- 页面布局截图 `shots/water_v35.png` 确认排期设置区两列下拉框与按钮完整显示在 1220×940 窗口内。

## 版本

v3.5 · WinUI 3 · Windows App SDK 2.7.2 · .NET 10 · Mica 云母 · 真实回放引擎（farm_service.py + farm_client.py）· 自带便携 Python（解压即用）· 关于页 + 在线更新（GitHub 项目地址）· 自动排期页自适应布局 + 倒计时选项稳定缓存 · 读游戏倒计时自动排下一轮（v2.9 修复整张大框选误读 0:08，整块与行候选统一评分）。

## v3.6：缤纷果坊两阶段（备果 + 首交 + 连交）+ 活动日历 + 保护期

- 新增任务【奇迹农场-果坊备果】（整点前提前 N 分钟只收不卖攒果）与【奇迹农场-果坊连交】（提交面板点提交→确认循环）；老的【奇迹农场-缤纷果坊】录制直接作为首交路线，旧录制无需重录。
- 整点开场先首交 1 次，再按每轮最多提交次数循环连交；到上限 / 窗口剩 30 秒 / 路线自检对不上 / 画面连续 2 次几乎无变化 / 急停自动停止；整点桶持久化幂等。
- 备果开始（未录备果则从整点开始）到本场结束为保护期，自动暂停【奇迹农场-无人机收果卖果】。
- 活动日历可配置（默认 `4:21-23;5:8-23;6:8-23`；支持 `2027-01-02:8-23` 加场、`2027-01-02:off` 停场）。
- 界面：运行页「特殊检测」新增整点前备果、每轮最多提交、活动日历；后端协议 3.6；`AppState.AppVersion`、侧栏与设置页版本更新到 v3.6。
## v3.7：断网/掉线重连后自动补跑收鱼（与安卓 v1.64 / Win7 v2.4 同步）

- 真机日志（安卓 v1.62 `20270101_230221`）根因：收鱼流程后段遇到游戏掉线/登录画面，`latefail` 后旧逻辑按每天定点排到第二天 13:27:20；网络状态没变导致自动重登发现得晚，重登后也没有把收鱼补跑。
- `farm_client.py`：新增 `recovery_offline_linked / recovery_should_retry` 纯函数与恢复补跑状态；`_play_worker` 的未确认收成、`mismatch`、回放中断失败分支都会调用 `_offline_related_failure` 检查当前画面/最近断网事件，命中则 `_hold_for_offline_recovery` 挂起并 10 分钟兜底，不再排到第二天；`_net_recover_worker` 只回放 1 遍恢复路线并复核当前画面，画面正常或已恢复时 `_schedule_recovery_retry_if_needed` 把任务提前到 10 秒后自动补跑（最多 2 次）；空闲调度每 20 秒巡检掉线/登录画面；自动运行/急停清空恢复状态。
- `farm_service.py` 协议 3.7；`AppState.AppVersion`、侧栏、设置页版本更新为 v3.7；根 README、`使用说明.txt` 同步。
- 验证：`test_recovery_v164.py` 33 项全过；`test_guofang_v163.py` 回归全过；WinUI v3.7 自包含发布启动正常。

## v3.8：缤纷果坊备果后清仓只卖非活动 + 30 秒倒计时提前收手（与安卓 v1.65 / Win7 v2.5 同步）

- 新增可选任务【奇迹农场-果坊清仓】：备果成功后自动跑一次，只勾【非活动】出售、保留带「曙光」标记的活动果，防止仓库果实 700 满仓后收不了；清仓不独立定时，只由【果坊备果】调用；没录时只写日志提醒（备果路线本身已含出售的可继续沿用）。
- 连交循环按实测一次连交耗时动态提前收手：`max(gf_window_guard_sec, 30) + clamp(实测耗时+1.5, 3~12)` 秒，默认约提前 35 秒停止发新点击；若路线突然变慢、失败发生在 21:09:29 之后，归因为「已到活动结束前 30 秒倒计时提示（正常收工）」，不再误报路线对不上。
- 修复 `gf_unchanged_stop=0` 被当成默认 2 的问题；运行页两阶段说明文案更新为「收果 + 清仓只卖非活动、留活动果」。
- `farm_service.py` 协议 3.8；`AppState.AppVersion`、侧栏、设置页版本更新为 v3.8。
- 验证：`test_guofang_v165.py` 全过；`test_guofang_v163.py`、`test_recovery_v164.py` 回归全过；WinUI v3.8 自包含发布启动正常。

## v3.9：缤纷果坊个人 2000 / 团队 8000 积分目标 + 积分牌 OCR（与安卓 v1.66 / Win7 v2.6 同步）

- 新规则：4 人房团队 8000 分满，个人满奖励最低 2000 分；人数不足或队友交得少时自己继续补交。
- 新增 `guofang_ocr.py`：按亮黄色定位「团队 / 个人」两块标签，读取标签上方白色「当前分/下一档」的分子；复用 `countdown_ocr` 模板 + 孔洞罚分，三个亮度阈值投票；被「积分第一！」气泡或角色遮挡时返回未读到。
- `farm_client._gf_submit_cycle`：开场、首交后、每次连交后读积分；个人<2000 或团队<8000 继续补交，双达标立即停；读得到积分牌且每轮上限选 3 次以上时自动最多补到 30 次（选 1 次仍强制只交一次）；读不到按原上限 / 画面连续无变化 / 结束前 30 秒倒计时保护兜底；连交路线失败但积分牌确认双达标时归类「自动停止」。
- 日志逐次打印「📊 果坊积分：团队 X/8000，个人 Y/2000」，结果写明最终积分；运行页文案说明新规则。
- `farm_service.py` 协议 3.9；`AppState.AppVersion`、侧栏、设置页更新为 v3.9；`APP_VERSION = 2.6`。
- 验证：`test_guofang_v166.py` 18 项全过（含录屏帧 0/0、450/450、遮挡帧）；`test_guofang_v165.py` 回归；WinUI v3.9 自包含发布启动正常。

## v3.11：缤纷果坊智能选果入口修复 + 面板预选校准（与安卓 v1.73 / Win7 v2.8 同步）

- 真机诊断包 `20270102_080445`（安卓 v1.72）显示：从发射器/房间出发时开场看不到积分牌，旧 `_gf_submit_cycle` 只在开场 `sr0.ok` 时才走智能选果，读不到就直接回退旧流程；旧流程跑完首交路线到达提交面板就记「首次提交完成（1/7）」，随后连交从面板起手时第 1 步指纹只有 0.066 对不上而结束。
- `farm_client._gf_submit_cycle`：开场读不到积分牌也先尝试 `_gf_submit_cycle_smart(sr0=None)`，由首交路线走到提交面板再读分；只有首交路线根本没走到面板（智能流程返回 False）才回退旧流程。
- `_gf_submit_cycle_smart`：支持 `sr0=None` / `ok=False`，开场未知时积分按 0 起算，到提交面板后 `_gf_read_score_retry` 读真实积分牌再决定；个人 ≥2000 在面板直接停。
- `_gf_select_and_submit_smart`：兼容面板已有旧勾选（例如被「全部」全选成 2029 分）。逐颗点卡读「提交可得」差值校准每颗分值与当前勾选状态，再按 `choose_subset` 的 `want[]` 只点击 `selected[i] != want[i]` 的卡（取消多余、补选缺口），读面板实测总分后提交。
- `farm_service.py` 协议 3.11；`AppState.AppVersion`、侧栏、设置页更新为 v3.11；`APP_VERSION = 2.8`；运行页说明文案同步。
- 验证：`test_guofang_v172.py` 68 项全过（含预选 2029 → 2000、`sr0=None` 到面板读 `1950` 只补 `50`、入口日志），`test_guofang_v166.py` 18 项、`test_guofang_v165.py`、`test_guofang_v163.py`、`test_recovery_v164.py` 33 项回归全过；WinUI v3.11 自包含发布构建成功。

## v3.10：缤纷果坊智能选果提交（与安卓 v1.72 / Win7 v2.7 同步）

- 规则：团队 8000 分满、个人满奖励最低 2000 分；个人不够 2000 时照常提交（全交也不够缺口就全交，当前档 + 团队档照拿），个人到 2000 立即停，不再主动包场团队 8000，剩余活动果留到下一场。
- 新增 `guofang_panel.py`：右侧白色提交面板定位、底部「提交可得：N积分」读分（复用 `countdown_ocr` 模板）、4×4 活动果卡 `find_cards`（`card_occupied` 加 9 个采样点至少 2 个彩色像素过滤空面板灰字）、绿色提交按钮 `submit_button_xy`、「姜柿来袭」奖励弹窗 `looks_like_reward_dialog` 与关闭点 `find_reward_close`；纯策略 `choose_subset(values, target)` 用 0/1 子集和选「≥目标且过冲最小、并列果数最少」的组合，全选 ≤ 目标返回全部。
- `ym_farm_bot.py`：`run_steps(..., step_hook=None)` 在每步等待后/执行前/全部完成后调用钩子，钩子返回 True 就提前收工并记 `last_stopped_early`；`farm_client._run_verified` 新增 `step_hook`，只在主路线首段（`resume == 0`）传给 `bot.run_steps`。
- `farm_client.py`：`_gf_submit_cycle` 开场读积分牌后优先走 `_gf_submit_cycle_smart`：首交/连交路线只用来走到提交面板（`_gf_open_panel_intercept` 每步前截图，看到面板立刻停）；逐颗点卡读「提交可得」差值探出分值，选果后取消多余卡并读面板实测总分，点提交、等面板关闭并关奖励弹窗；提交后读积分牌实测，读不到按本批加分估算；个人 ≥2000 / 倒计时保护 / 急停 / 无活动果 / 无面板自动停；没录【果坊连交】只交首批；提交面板识别不可用时回退 v3.9 的 2000/8000 连续提交流程。
- `farm_service.py` 协议 3.10；`AppState.AppVersion`、侧栏、设置页更新为 v3.10；`APP_VERSION = 2.7`；运行页说明文案改为智能选果规则。
- 验证：`test_guofang_v172.py` 59 项全过（10 张参考帧面板/读分/7 卡/弹窗、缺 50 分精准选果、全交 70 分、个人已满 0 批、读不到积分牌按 +450 估算 5 批停等）；`test_guofang_v166.py` 18 项、`test_guofang_v165.py`、`test_guofang_v163.py` 回归全过；WinUI v3.10 自包含发布构建成功。
