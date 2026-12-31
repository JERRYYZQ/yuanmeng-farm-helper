# 元梦农场助手 · 电脑版 Win7 通用版（经典窗口界面 · 解压即用 · v2.0）

## 为什么 Win7 是这个版本

| 组件 | Win7 能不能用 | 结论 |
|---|---|---|
| WinUI 3 / Windows App SDK 2.7 | ❌ 最低要求 Win10 1809（17763） | WinUI 3 的 v2.x 电脑版在 Win7 上无论如何都跑不起来 |
| .NET 10 | ❌ 微软已不支持 Win7 / 8.1 | 同上 |
| Python 3.12 | ❌ 只支持 Win8.1 以上 | 换成 **Python 3.8.10**（官方最后一个支持 Win7 的版本，2021-05 发布，带 tkinter） |
| Pillow 13 | ❌ 不支持 Python 3.8 / Win7 | 换成 **Pillow 7.2.0**（Pillow 官方文档里 Win7 测过的最后一代；引擎只用到 ImageGrab.grab / crop / convert("L") / resize(Image.BILINEAR)，7.2 全都有） |
| UCRT 运行库 | Win7 SP1 默认没有（要 KB2999226） | 把 Python 3.8.10 安装器自带的 **ucrt.msi**（官方）里的 `ucrtbase.dll` + 40 个 `api-ms-win-*.dll` 放到 `python64\` / `python32\` 根目录（app-local 部署），没打过补丁的 Win7 SP1 也能跑 |

界面是**经典 tkinter 窗口界面**（`farm_client.py`），引擎是同一套 `farm_client.py + ym_farm_bot.py`（跟手机版 v1.52 / WinUI 3 版 v3.2 完全同步：录制/回放、备用路线/复位、画面自检防撞歪、失败重试、收花按成熟时刻自动排、收动物自动排下一轮、**读倒计时自动排下一轮**、浇水加速、自动来回切换、断网/波动恢复自动重登、缤纷果坊整点窗口、定点+间隔，外加「关于与更新」作者/声明/在线检查更新）。

## 包里有什么

```
元梦农场助手_Win7版/
  元梦农场助手.bat      ← 双击启动（GBK 编码；自动选 32/64 位 python；脚本自己弹 UAC 提权）
  使用说明.txt
  README_Win7版.md
  farm_client.py        ← 经典窗口界面 + 调度 + 关于与更新（从项目根同步）
  countdown_ocr.py      ← 倒计时画面 OCR（纯 Pillow 模板匹配，farm_client.py 导入）
  ym_farm_bot.py        ← 录制/回放引擎（从项目根同步，未改动）
  python64/             ← 便携 Python 3.8.10 64 位（tkinter + Pillow 7.2.0 + UCRT）≈ 35.6 MB
  python32/             ← 便携 Python 3.8.10 32 位（同上）≈ 32.6 MB
```

- 没带 `farm_config.json`：第一次启动会在本文件夹自动生成默认配置（21 个任务、全部未录制）；想沿用旧电脑的设置，把旧 `farm_config.json` 复制到 bat 同目录即可。
- 两个 Python 都是从官方安装器（python-3.8.10-amd64.exe / python-3.8.10.exe，MD5 与 python.org 公布值一致：`62cf1a12a5276b0259e8761d4cf4fe42` / `b355cfc84b681ace8908ae50908e8761`）静默装出来再精简的：删了 distutils / ensurepip / idlelib / venv / unittest / lib2to3 / turtledemo / tcl 的 tix、demos、.lib，保留了 tkinter 和全部标准库运行件。
- `.bat` 选架构逻辑：`PROCESSOR_ARCHITECTURE`（含 `PROCESSOR_ARCHITEW6432` 兜底）是 AMD64/ARM64 → `python64\pythonw.exe`，否则 → `python32\pythonw.exe`；找不到就提示并 pause。

## 已验证（都在本机 Win11 上、用包内自带的这份 Python 3.8.10 跑的）

1. 把整个包拷到全新临时目录后：
   - `python64\python.exe` / `python32\python.exe` 都能起：`3.8.10 64 bit` / `3.8.10 32 bit`，`sys.prefix` 指向各自文件夹（可重定位）。
   - `tkinter`：Tk 8.6.9，能建 Tk 根窗口（含 `🌐 🔎 ▶ ☑` 这些字符写入 Text 控件不报错——Windows 的 Tcl 用 UTF-16，非 BMP 字符没问题）。
   - `PIL 7.2.0`：`ImageGrab.grab(bbox=...)` 截屏成功；`ym_farm_bot.vp_make` / `vp_compare` 对同一张图相似度 `1.0`（画面自检可用）。
   - 断网检测用的 `socket.create_connection(("www.baidu.com", 443))` 成功。
   - `ym_farm_bot.load_cfg()` 在无配置时自动生成 21 个任务、全部未录制。
   - `farm_client.FarmClient(tk.Tk())` 界面能完整建起来（含日志写入）。
2. 启动器 `.bat`：
   - `PROCESSOR_ARCHITECTURE=AMD64` → 起的是 `python64\pythonw.exe farm_client.py`，窗口标题「元梦之星 · 农场自动助手」；
   - `PROCESSOR_ARCHITECTURE=x86` → 起的是 `python32\pythonw.exe farm_client.py`，同样正常出窗口；
   - 截图见包内 `界面截图_Win7版.png`（就是这份 Python 3.8.10 跑出来的 tkinter 界面）。
3. 代码兼容性：`farm_client.py` / `ym_farm_bot.py` 本身带 `from __future__ import annotations`，没有 3.9+ 语法/API（没有 `removeprefix`、`dict |`、`match`、`functools.cache`、`pairwise` 等）；用到的 Win32 API 全是 XP/Vista 就有的（SendInput / SetWindowsHookExW / EnumWindows / GetWindowRect / ShellExecuteW / SetProcessDPIAware...），没有 Win8+/Win10 专属 API。

**没法在本机验证的**：真正的 Windows 7 机器（本机是 Win11）。但包内 Python / Tk / Pillow 都是官方支持 Win7 的版本，UCRT 也按微软 app-local 方式带上了。如果某台 Win7 真出问题，把现象（截图/报错）发我。

## 使用注意

- 需要 Windows 7 **SP1** 或更新；32 位 / 64 位通用；Win8/8.1/10/11 也能用（想用经典界面时）。
- 双击 `元梦农场助手.bat` 后会弹 UAC（`farm_client.py` 自己用 `ShellExecuteW runas` 重新拉起自己），点「是」，否则录制钩子抓不到模拟器管理员窗口的按键。
- 必须先开模拟器里的元梦之星，游戏窗口标题含「元梦之星」；录制存屏幕绝对坐标，换分辨率/缩放比例后旧录制要重录。
- 老版本坑照旧：Win7 上「微软雅黑 UI」字体没有，Tk 自动退回系统字体，界面照常显示（只是字形略不同）。
- 如果 Win7 真的遇到缺 DLL 提示（极老的 Win7 SP1 没装任何 VC 运行库），包里 `python64/vcruntime140.dll`、`ucrtbase.dll`、`api-ms-win-crt-*.dll` 已经都在，正常不会缺。

## v1.1/v1.2/v1.3/v1.4/v1.5/v1.6/v1.7/v1.8/v1.9/v2.0：关于与在线更新

- 窗口底部状态栏右侧多了 **「关于与更新」** 按钮（只在手动点击时弹窗，不会影响 WinUI 3 后端把它隐藏起来当引擎用）。
- 弹窗内容：`元梦农场助手 · Win7 经典版 v2.0`、`作者：Jerry　·　元梦之星 ID：独钓万古`、`GitHub 项目地址：github.com/JERRYYZQ/yuanmeng-farm-helper`（蓝色可点击，用默认浏览器打开项目地址；v1.2 起不再指向个人主页）、`声明：仅供学习交流与个人使用，请勿用于商业用途或违反游戏规则的行为。`、当前版本、**检查更新** 按钮与状态文字。
- 检查更新走 GitHub 网页跳转，不用 API（避免匿名限流）：`/releases/latest` 的 302 Location 取最新 tag → `/releases/expanded_assets/<tag>` 里按附件名 `yuanmeng-farm-helper-win7-v<版本>.zip` 找最高版本 → 与当前 `2.0` 按数字段比较。
  - 有新版 → 询问「现在用浏览器打开新版下载吗？」，打开的是 Release 里的新版压缩包链接（解压覆盖原文件夹，配置和录制保留）。
  - 已是最新 → 弹「当前已经是最新版本 v2.0」。
  - 失败（没网/连不上 GitHub）→ 状态显示原因，并询问要不要打开发布页在浏览器里手动看。
- 兼容 Python 3.8.10：用 `urllib.request` + 系统代理（Windows Internet 选项），线程里查、`root.after` 回 UI；实测 v1.1 能解析 `v1.41-pc2.3`，v1.3 解析 `v1.45-pc2.5` 正常。

## v1.3：收动物自动排下一轮（与安卓 v1.45 / WinUI 3 v2.5 同步）

- 界面在「手动种的」一行下方新增：`☐ 收动物自动排下一轮` 开关（默认关闭）+ `动物时长 [8/16/32 小时动物]` 下拉 + 状态文字。
- 自动运行【星宝农场-收动物】成功后，下一轮排到 `收完时刻 + 实测间隔`：8 小时动物 → 5 小时 25 分；16 小时动物 → 10 小时 50 分；32 小时动物 → 21 小时 40 分。
- 还没自动收过时，首次仍按任务行自己的定点 / 间隔；一旦收过一次，这一行的定点 / 间隔不再生效（想改回手动定时就关掉开关）。
- 切换动物时长按 `上次收完时刻 + 新间隔` 立刻重算；关闭开关清掉自动排期、恢复任务行原来的定点 / 间隔；点「测一遍」不改排期。混养不同时长动物时按最短一档选（例如 8 / 16 混种选 8 小时），免得漏收。
- 版本：`farm_client.APP_VERSION = 1.3`；配置新增 `animal = {auto, cycle, last_ts, next_ts}`。

## v1.4：读倒计时自动排下一轮（与安卓 v1.46 / WinUI 3 v2.6 同步）

- 需求：钓鱼 / 加工 / 贵宾 / 顾客等任务的时长受装备或农场加成影响会变短，不想手填固定时长，直接读游戏里显示的倒计时，把下一轮排到它归零后的准确时刻。
- 界面：在「收动物自动排下一轮」一行下面新增一行 `读倒计时自动排期：任务 [下拉] 格式 [下拉] ☐ 开启 [截屏校准]` 与状态文字。任务下拉默认包含 星宝农场-收鱼 / 收动物 / 收花 / 收加工物 / 收贵宾、星宝小岛-顾客 1/6/12/24 小时，并自动并入配置里其它非切换/复位/恢复/浇水的任务；格式支持 `时:分:秒`、`分:秒`、`时:分`、`成熟时刻 时:分`、`成熟时刻 时:分:秒`、`天 时:分:秒`、`天 时:分`、`天 时`。
- 校准：点「截屏校准」→ 4 秒后连截两帧（间隔约 1.15 秒）→ 弹出裁剪校准窗口 → 在截图上拖框圈住倒计时文字（可移动/重拖、看局部放大图）→ 选格式 →「识别预览」分别读两帧并校验秒数差是否符合真实间隔 →「保存并启用」。任务录制最后要停在显示倒计时的界面。
- 运行时：每次**自动运行成功**后等约 0.7 秒连截两帧分别 OCR：带秒格式要求两帧读数差与真实间隔相差 ≤3 秒，通过则 `下一轮 = 第 2 帧时刻 + 读数 + 2.5 秒`；只到分钟的格式要求差值在合理范围，`下一轮 = 第 2 帧时刻 + 读数×60 + 65 秒`；最多试 2 次，失败只记日志并回退任务行原来的定点 / 间隔。「测一遍」不改排期。
- 优先级：读倒计时锚点 > 收动物锚点 > 水成熟锚点 > 任务行定点 / 间隔；关掉开关清掉该任务的倒计时锚点并恢复任务行定时。
- 实现：新增 `countdown_ocr.py`（纯 Pillow：多掩膜 Otsu 二值化 + 24×32 字形模板 Jaccard 匹配 + 两遍分类；支持数字、`:`、中文单位 天/时/分/秒）；`farm_client.py` 增加 `countdown = {"sel", "items": {task: {enabled, roi, fmt, last_text, last_sec, last_ts, next_ts, cal_ts}}}` 配置、`_cd_after_task()` / 校准弹窗 / 状态文字；`farm_service.py` hello 升到 2.6 并新增 `set_countdown` / `set_countdown_sel` / `countdown_calibrate` 命令。
- 已验证：包内 Python 3.8.10 + Pillow 7.2 中 `countdown_ocr` 模板预热并正常识别（24 套模板）；`farm_client.py` 在 Py3.8 下语法/导入/界面构建正常；根目录 `%TEMP%\test_cd_client.py`、`test_cd_dialog.py`、`test_cd_service.py` 全部通过；校准弹窗预览截图确认 Win7 界面正常。
- 版本：`farm_client.APP_VERSION = 1.4`（`APP_VERSION_LABEL = "Win7 经典版 v1.4"`）。

## v1.5：宽松框选自动定位倒计时 + 校准预览显示时长（与安卓 v1.47 / WinUI 3 v2.7 同步）

- 修复真实游戏白底卡片橙字「20:57成熟」框住整张卡片时 `没切出数字` 的问题：`countdown_ocr.py` 的 `recognize_timer` 在整块识别失败后，会在 ROI 内用局部对比度（26/60 两档阈值）找文字行候选并逐行试读，自动定位到倒计时小行；第 2 帧带第 1 帧的 `sub_roi` 作为 `hint_roi`，两帧读同一行、也更快。
- 校准弹窗：提示改成「框大一点、比如整张卡片也行，会自动在框里找倒计时」；预览结果同时显示「第1帧：0:20:57（= 20分57秒） · 第2帧：… · 按此排期 = 20分57秒」，并固定提示「时:分」会把 20:57 当成 20小时57分、默认「时:分:秒」最稳；自动定位后下方放大显示实际读取的小行；失败文案不再要求「把框收紧」。
- 运行时：`_cd_after_task` 第 2 帧传 `hint_roi=r1.get("sub_roi")`，日志写「已在框内自动定位到倒计时」与实际时长语义；原有两帧校验、失败回退、定点/间隔语义不变。
- 验证：真实截图缩略图 1064×665 宽松框（整张鱼饵卡）读取 `0:20:57 = 1257 秒`、`auto_located=True`、hint 流程两帧一致；模拟手机分辨率 3008×1880 同样读取成功；5 组合成图（白底橙字、深色 HUD、日时分秒、中文单位、手机小字）全过；包内 Python 3.8.10 + Pillow 7.2 实测通过。
- 版本：`farm_client.APP_VERSION = 1.5`（`Win7 经典版 v1.5`）。

## v1.6：同步验证真机「22:41成熟」识别修复（与安卓 v1.48 / WinUI 3 v2.8 同步）

- 问题回顾：真机截图白底卡片橙字 `22:41成熟`（格式选「时:分」）曾被误读成 `17:00（= 1天17小时）` 或只剩 `0:41`，导致自动排期错位。
- 同步内容：`countdown_ocr.py` 沿用并回归验证整行文字带候选定位（水平投影优先、跳过卡片边框、连通域细长比放宽到 14）+ 候选「原框 → 内缩 5% → 左右各放宽 25% / 上下各放宽 15%」补救 + 重叠框去重 + 读数完整性优先（数字更全、置信度更高），对真机 3008×1880 截图与缩略图、白底橙字 / 深色 HUD / 中文单位 / 手机小字 / `hint_roi` 两帧流程均通过。
- 版本：`farm_client.APP_VERSION = 1.6`（`Win7 经典版 v1.6`）；运行时包内置 Python 3.8.10 32/64 位与 Pillow 7.2 未变。

## v1.7：修复整张大框选时误读 0:08（与安卓 v1.49 / WinUI 3 v2.9 同步）

- 问题：真机截屏校准框了整张鱼饵卡片，卡片底部橙字 `23:47成熟`（格式选「时:分」）却被读成 `0:08（= 8分）`，预览条显示整块大 ROI。
- 同步修复：`countdown_ocr.py::recognize_timer` 整块读数不再直接早退，而是与框内文字行候选一起按 score 比较取最高；真机 `23:47` 行候选约 1.03 胜过整块 0.88，`sub_roi` 自动缩到真正的那一行。低分误读不再占住整张卡片的重叠去重范围。
- 验证：新真机截图大 ROI 在 Win7 内置 Python 3.8 下读出 `23:47 = 85620 秒`、`auto_located=True`；原 `22:41` 与电脑版 Python 回归（白底橙字、深色 HUD、中文单位、手机小字、hint 流程）全过。
- 版本：`farm_client.APP_VERSION = 1.7`（`Win7 经典版 v1.7`）；运行时包内置 Python 3.8.10 32/64 位与 Pillow 7.2 未变。

## v1.8：每天定点时间统一 00..23 + 日志显示「今天 / 明天」（与安卓 v1.50 / WinUI 3 v3.0 同步）

- 问题：旧版定点小时下拉是 `1..24`，0 点显示成 `24`，0 点 20 分只能选成 `24:20` 且分钟被强制归 `00`；0 点配置被写成 `24:00`，容易和次日混淆。
- 修复：`farm_client.py` 任务行「每天定点」小时下拉改为 `00..23`，0 点就是 `00` 点、分钟可选 00~59，配置统一存 `00:MM`；`fmt_at(0)` 返回 `00:00`，`parse_at("24:00")` 兼容旧配置并归一到 0 点；`_write_at` 不再强制 24 点归 00；`_set_harvest_at` / 撤销恢复 / `_show_at` 同步显示 `00`；「手动种的」本轮种下小时下拉也统一 `00..23`；新增 `fmt_day_clock`，选时与运行状态的「下次」明确写「今天 HH:MM / 明天 HH:MM / 后天 HH:MM」。
- 验证：Python 编译与 `fmt_at / parse_at / _next_slot` 测试通过：`fmt_at(0)=="00:00"`、`parse_at("24:00")==0`、今天未到的时刻排今天、已过的时刻排明天。
- 版本：`farm_client.APP_VERSION = 1.8`（`Win7 经典版 v1.8`）；运行时包内置 Python 3.8.10 32/64 位与 Pillow 7.2 未变。

## v1.9：修复读倒计时 `0:08` 排成 8 小时 + 定点/鱼塘延迟余量（与安卓 v1.51 / WinUI 3 v3.1 同步）

- 问题：每天定点 00:56 收鱼时，00:56:00 准点开跑抢在鱼塘成熟之前（成熟后实际还有约 1 分钟倒计时）；收鱼后读倒计时 `0:08（时:分 = 8 分）`，下一轮却排到 8 小时 01 分 04 秒后。
- 根因：`farm_client._cd_after_task` 的非秒分支 `next_ts = t2 + s2 * 60.0 + 65.0` 把已经是秒的 `s2`（480）又按分钟乘了 60；`_next_slot` 定点按 `HH:MM:00` 精确返回，没有给鱼塘成熟后的倒计时留余量。
- 修复：非秒分支改为 `next_ts = t2 + s2 + CD_MINUTE_GRACE_SEC`（140 秒 = 60 秒取整误差 + 80 秒成熟后倒计时/延迟），带秒分支 `next_ts = t2 + s2 + CD_GRACE_SEC`（80 秒）；`_next_slot` 每天定点锚点统一 `+ FIXED_TIME_GRACE_SEC`（80 秒 = 1 分 20 秒）；定点开启/修改日志写明「后多等 80 秒开始（含鱼塘成熟后约 1 分钟倒计时）」。`farm_client.APP_VERSION = 1.9`。
- 验证：Win7 内置 Python 3.8.10 导入通过；逻辑测试 `00:56` 定点 → 今天 00:57:20 触发、已过 00:57:20 → 明天 00:57:20；`0:08（时:分）` → 620 秒后（非 8 小时）；`0:08:29（时:分:秒）` → 589 秒后。

## v2.0：新增成熟时刻（钟点）格式，按 `0点56分` 自动排下一轮（与安卓 v1.52 / WinUI 3 v3.2 同步）

- 问题：游戏显示 `0:56` 是成熟钟点（0点56分）而非 56 分钟倒计时；旧版只有倒计时格式，排期会差 1 小时。
- 修复：`countdown_ocr.py` 新增 `ckhm`「成熟时刻 时:分」、`ckhms`「成熟时刻 时:分:秒」；`farm_client.next_clock_ts` 按本地当天 0 点 + 钟点 + 余量计算下一次，已过顺延明天；`_cd_after_task` 成熟时刻分支要求两帧读数完全一致（钟点固定），`ckhm` 余量 140 秒、`ckhms` 余量 80 秒；`APP_VERSION = 2.0`。
- 用法：排期页格式下拉选「成熟时刻 时:分」（带秒画面选「成熟时刻 时:分:秒」）→ 截屏校准 → 识别预览显示 `0:56（= 0点56分）` → 保存并启用。
- 验证：Win7 包内置 Python 3.8.10 导入 `farm_client.py` v2.0 通过；合成图 `0:56` 识别为 3360 秒并显示 `0点56分`；`00:08` → 当天 `00:58:20`、`00:58:20` 起 → 次日 `00:58:20`。
