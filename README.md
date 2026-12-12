<div align="center">

# Komari Desktop

**轻量、原生、高颜值的 Windows 桌面与任务栏 Komari 节点监控客户端**

[![Latest Release](https://img.shields.io/github/v/release/daha1216/komari-desktop-card?display_name=tag&style=flat-square&color=10b981)](https://github.com/daha1216/komari-desktop-card/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20x64-0ea5e9?style=flat-square)](https://github.com/daha1216/komari-desktop-card/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/daha1216/komari-desktop-card/total?style=flat-square&color=6366f1)](https://github.com/daha1216/komari-desktop-card/releases)

原生任务栏常驻监控 · 10 套社区复刻桌面卡片（34 种形态） · 托盘集群速览 · 多页原生主控制台

[立即下载 v0.10.3](https://github.com/daha1216/komari-desktop-card/releases/latest) · [功能一览](#核心功能) · [快速开始](#快速开始) · [低功耗模式](#低功耗模式) · [安全与隐私](#安全与隐私) · [致谢](#致谢)

<br />

![Komari Desktop 全景展示](docs/screenshots/hero-showcase.png)

</div>

---

> 本程序为独立 Windows 桌面客户端，不包含服务端面板或节点探针；正式发行包仅包含可执行程序与第三方开源许可说明，不含任何个人服务器地址、凭据或历史数据。下文截图均使用脱敏演示节点实机渲染生成。

## 界面预览

### 1. 任务栏 9 项指标自由排序 · 圆形颜色轮盘 · 托盘集群速览

在主控制台内即可自由勾选与编排任务栏显示指标（`实时网速 / 平均延迟 / 丢包率 / CPU / 内存 / 磁盘 / 负载 / 已用流量 / 节点简称`），支持左右停靠与 `0–480 px` 水平避让微调；通过交互式圆形颜色轮盘可对「主文字色」「主强调色」「次强调色」独立调色，左键点击任务栏小组件或托盘图标即可弹出全集群实时概览。

![任务栏自由编排、圆形颜色轮盘与托盘集群速览](docs/screenshots/taskbar-colorwheel-v0101.png)

### 2. 原生 Windows 任务栏监控多形态与深浅适配

默认开启，原生透明贴合 Windows 10 / 11 主显示器任务栏（兼容居中与左对齐任务栏、深浅系统主题及高 DPI 缩放），支持全屏游戏/视频自动隐藏、重启资源管理器自动重挂与极低资源占用（稳态单帧重绘约 `0.33 ms`）。

![原生 Windows 任务栏监控小组件多形态预览](docs/screenshots/taskbar-widget-live.png)

### 3. 桌面悬浮卡片（10 套社区主题 × 34 种卡片形态）

支持同时挂载多张独立桌面卡片，自由搭配主题、卡片形态、毛玻璃/原色/纯白背景材质、不透明度（`10%–100%`）与等比缩放（`90%–125%`）；支持 `Win+D` 显示桌面防丢失保活、多屏混合缩放边缘磁吸与全屏游戏/视频自动退让。

![桌面悬浮卡片多主题实拍](docs/screenshots/desktop-cards-showcase.png)

### 4. 托盘集群速览（浅色 / 深色自适应）

点击任意节点可展开完整系统硬件、流量与三网延迟详情，底部一键切换桌面卡片显隐、全部置顶与全部锁定。

![托盘集群速览小窗浅色与深色对比](docs/screenshots/tray-quick-peek.png)

### 5. 原生多页主控制台

内置 Komari 面板页、桌面卡片工作台、本机 vs 节点双视角诊断与原生告警、连接与静默更新检查以及 AI 一键部署指引。

![原生主控制台与 10 套主题工作台](docs/screenshots/console-themes-workbench.png)

---

## 核心功能

| 模块 | 能力说明 |
| :--- | :--- |
| **原生任务栏小组件** | 默认常驻主任务栏，支持左右停靠、`0–480 px` 避让微调、4 套预设、9 项指标自由组合与从左到右排序、圆形颜色轮盘自由调色；左键呼出集群速览，右键原生菜单快速切换位置、节点与预设。 |
| **10 套社区复刻主题** | 涵盖 `Glassmorphism`、`Glassmorphism Enhanced`、`Horizon`、`LuminaPlus`、`Komari Next`、`Mochi`、`Transit`、`Material`、`Ink`、`Butterfly`，共 `34` 种原版卡片形态。 |
| **托盘集群速览** | 左键秒开全集群状态列表，单节点展开硬件配置、总流量、三网延迟及快照复制/诊断/网页直达；右键托盘保留完整快捷菜单。 |
| **一键硬件与三网诊断** | 悬停卡片顶栏点击 `ⓘ` 查看完整硬件、Swap、负载、连接数与在线时长；支持自选最多 `3` 条探测线路，并在控制台一键对比本机直连与节点侧回程延迟。 |
| **桌面常驻与系统适配** | 多卡独立绑定不同节点、多屏混合缩放磁吸与热插拔自动回弹、`Win+D` 显示桌面保活不隐藏、全屏游戏/视频自动退让、休眠唤醒自动重连与登录静默自启（默认关闭，按需开启）。 |

---

## 快速开始

1. 前往 [Releases 最新版本](https://github.com/daha1216/komari-desktop-card/releases/latest) 下载 `Komari-Desktop-MyGo-v0.10.3-windows-x64.zip`（或便携单文件 `Komari-Desktop-MyGo.exe`），解压到长期保留的可写目录后双击运行。
   - 如需免连接直接体验界面，可附加 `--demo` 参数启动演示模式。
2. 在主控制台「连接与更新」页配置你的 Komari 面板连接方式：
   - **HTTPS 直连**：填写面板地址；公开面板留空账号密码即可，私有面板支持账号密码（含两步验证）或密钥登录。
   - **SSH 隧道**：适用于仅监听服务器本机回环端口的面板，填写 SSH 主机、端口、用户名、私钥文件、已核验的 `known_hosts` 文件及远端回环端口。程序仅建立只读转发隧道，不会向服务器部署文件或执行远端命令。
3. 点击测试连接并保存，即可同时启用桌面悬浮卡片、主任务栏监控小组件与托盘集群速览。

## 低功耗模式

v0.10.3 默认减少任务栏重复绘制、卡片更新时的线路计算和历史探测数据占用。常用任务栏、偶尔查看桌面卡片的用户还可以开启低功耗模式。

从托盘退出已有实例，在程序目录打开 PowerShell，运行以下命令。环境变量仅对当前终端及其启动的进程生效。

```powershell
$env:KOMARI_LOW_POWER = '1'
.\Komari-Desktop-MyGo.exe
```

该模式关闭卡片的循环装饰动画，保留状态颜色、数据刷新和告警。手动隐藏全部卡片满 30 秒后，客户端会释放卡片窗口。再次显示会按已保存的配置重新加载，临时子页面和未提交的输入不会保留。全屏自动隐藏不会触发释放。控制台内嵌面板打开时，WebView2 仍可能驻留。

要恢复默认模式，从托盘退出后直接双击程序即可。若已在 Windows 中单独设置同名环境变量，请先将其设为 `0`。

---

## 系统要求与检查更新

- **运行环境**：Windows 10 / 11 (x64)。桌面悬浮卡片依赖系统内置的 Microsoft Edge 运行时组件（Windows 11 默认自带）；任务栏监控小组件与原生控制台无需额外依赖即可独立运行。
- **更新检查**：主控制台「连接与更新」页可检查本仓库最新稳定发行版、Komari 服务端及主题更新，并校验文件 SHA-256 哈希；不会在后台静默下载或覆盖程序。

## 安全与隐私

- 所有面板地址、账号密码与密钥凭据均由 Windows 系统加密机制仅保存在当前本机用户配置中，绝不上传第三方服务器。
- 第三方开源组件许可说明见发行压缩包内的 `THIRD-PARTY-NOTICES.txt`。

---

## 致谢

感谢以下开源项目、生态作者与社区主题仓库的支持与启发，所有上游项目与主题设计均归原作者所有：

### 核心生态与技术参考

- [komari-monitor/komari](https://github.com/komari-monitor/komari) — 开源轻量服务器监控面板与探针项目
- [egoist/mygo](https://github.com/egoist/mygo) — 原生跨平台桌面应用框架，为本客户端的主控制台、系统托盘与窗口管理提供底层支持
- [ferloom/Wireless-Device-Battery-Monitor](https://github.com/ferloom/Wireless-Device-Battery-Monitor) — Windows 任务栏原生透明小组件的实现思路参考
- [rainmeter/rainmeter](https://github.com/rainmeter/rainmeter) — Windows 11 显示桌面（`Win+D`）桌面组件保活方案参考

### 10 套社区主题（皮肤）仓库

| 主题名称 | 原版开源仓库 |
| :--- | :--- |
| **Glassmorphism** | [sanrokamlan-prog/komari-theme-Glassmorphism](https://github.com/sanrokamlan-prog/komari-theme-Glassmorphism) |
| **Glassmorphism Enhanced** | [casiuna/Glassmorphism-Enhanced](https://github.com/casiuna/Glassmorphism-Enhanced) |
| **Horizon** | [Dowsion-dev/Komari-Theme-Horizon](https://github.com/Dowsion-dev/Komari-Theme-Horizon) |
| **LuminaPlus** | [shanyang242/Komari-Theme-LuminaPlus](https://github.com/shanyang242/Komari-Theme-LuminaPlus) |
| **Komari Next** | [tonyliuzj/komari-next](https://github.com/tonyliuzj/komari-next) |
| **Mochi** | [svnmoe/komari-web-mochi](https://github.com/svnmoe/komari-web-mochi) |
| **Transit** | [yyy622hhh/komari-theme-transit](https://github.com/yyy622hhh/komari-theme-transit) |
| **Material** | [Liebesfreud/Komari-Material](https://github.com/Liebesfreud/Komari-Material) |
| **Ink** | [jacob-bytes/komari-theme-ink](https://github.com/jacob-bytes/komari-theme-ink) |
| **Butterfly** | [TomorrowX6/Komari-Butterfly](https://github.com/TomorrowX6/Komari-Butterfly) |
