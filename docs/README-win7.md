# 元梦农场助手 · 电脑版 Win7 通用版（经典窗口界面 · 解压即用 · v1.3）

## 为什么 Win7 是这个版本

| 组件 | Win7 能不能用 | 结论 |
|---|---|---|
| WinUI 3 / Windows App SDK 2.7 | ❌ 最低要求 Win10 1809（17763） | WinUI 3 的 v2.x 电脑版在 Win7 上无论如何都跑不起来 |
| .NET 10 | ❌ 微软已不支持 Win7 / 8.1 | 同上 |
| Python 3.12 | ❌ 只支持 Win8.1 以上 | 换成 **Python 3.8.10**（官方最后一个支持 Win7 的版本，2021-05 发布，带 tkinter） |
| Pillow 13 | ❌ 不支持 Python 3.8 / Win7 | 换成 **Pillow 7.2.0**（Pillow 官方文档里 Win7 测过的最后一代；引擎只用到 ImageGrab.grab / crop / convert("L") / resize(Image.BILINEAR)，7.2 全都有） |
| UCRT 运行库 | Win7 SP1 默认没有（要 KB2999226） | 把 Python 3.8.10 安装器自带的 **ucrt.msi**（官方）里的 `ucrtbase.dll` + 40 个 `api-ms-win-*.dll` 放到 `python64\` / `python32\` 根目录（app-local 部署），没打过补丁的 Win7 SP1 也能跑 |

界面是**经典 tkinter 窗口界面**（`farm_client.py`），引擎是同一套 `farm_client.py + ym_farm_bot.py`（跟手机版 v1.45 / WinUI 3 版 v2.5 完全同步：录制/回放、备用路线/复位、画面自检防撞歪、失败重试、收花按成熟时刻自动排、收动物自动排下一轮、浇水加速、自动来回切换、断网/波动恢复自动重登、缤纷果坊整点窗口、定点+间隔，外加「关于与更新」作者/声明/在线检查更新）。

## 包里有什么

```
元梦农场助手_Win7版/
  元梦农场助手.bat      ← 双击启动（GBK 编码；自动选 32/64 位 python；脚本自己弹 UAC 提权）
  使用说明.txt
  README_Win7版.md
  farm_client.py        ← 经典窗口界面 + 调度 + 关于与更新（从项目根同步）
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

## v1.1/v1.2/v1.3：关于与在线更新

- 窗口底部状态栏右侧多了 **「关于与更新」** 按钮（只在手动点击时弹窗，不会影响 WinUI 3 后端把它隐藏起来当引擎用）。
- 弹窗内容：`元梦农场助手 · Win7 经典版 v1.3`、`作者：Jerry　·　元梦之星 ID：独钓万古`、`GitHub 项目地址：github.com/JERRYYZQ/yuanmeng-farm-helper`（蓝色可点击，用默认浏览器打开项目地址；v1.2 起不再指向个人主页）、`声明：仅供学习交流与个人使用，请勿用于商业用途或违反游戏规则的行为。`、当前版本、**检查更新** 按钮与状态文字。
- 检查更新走 GitHub 网页跳转，不用 API（避免匿名限流）：`/releases/latest` 的 302 Location 取最新 tag → `/releases/expanded_assets/<tag>` 里按附件名 `yuanmeng-farm-helper-win7-v<版本>.zip` 找最高版本 → 与当前 `1.3` 按数字段比较。
  - 有新版 → 询问「现在用浏览器打开新版下载吗？」，打开的是 Release 里的新版压缩包链接（解压覆盖原文件夹，配置和录制保留）。
  - 已是最新 → 弹「当前已经是最新版本 v1.3」。
  - 失败（没网/连不上 GitHub）→ 状态显示原因，并询问要不要打开发布页在浏览器里手动看。
- 兼容 Python 3.8.10：用 `urllib.request` + 系统代理（Windows Internet 选项），线程里查、`root.after` 回 UI；实测 v1.1 能解析 `v1.41-pc2.3`，v1.3 解析 `v1.45-pc2.5` 正常。

## v1.3：收动物自动排下一轮（与安卓 v1.45 / WinUI 3 v2.5 同步）

- 界面在「手动种的」一行下方新增：`☐ 收动物自动排下一轮` 开关（默认关闭）+ `动物时长 [8/16/32 小时动物]` 下拉 + 状态文字。
- 自动运行【星宝农场-收动物】成功后，下一轮排到 `收完时刻 + 实测间隔`：8 小时动物 → 5 小时 25 分；16 小时动物 → 10 小时 50 分；32 小时动物 → 21 小时 40 分。
- 还没自动收过时，首次仍按任务行自己的定点 / 间隔；一旦收过一次，这一行的定点 / 间隔不再生效（想改回手动定时就关掉开关）。
- 切换动物时长按 `上次收完时刻 + 新间隔` 立刻重算；关闭开关清掉自动排期、恢复任务行原来的定点 / 间隔；点「测一遍」不改排期。混养不同时长动物时按最短一档选（例如 8 / 16 混种选 8 小时），免得漏收。
- 版本：`farm_client.APP_VERSION = 1.3`；配置新增 `animal = {auto, cycle, last_ts, next_ts}`。