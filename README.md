<p align="center"><img src="assets/minteus-icon.png" width="96" height="96" alt="Minteus 变脸图标"></p>

# Minteus 变脸｜Windows 实时 AI 换脸软件（不露脸直播换脸 · 虚拟摄像头 · OBS · 视频会议）

[![最新版本](https://img.shields.io/github/v/release/Link2theWorld/Minteus?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/Link2theWorld/Minteus/releases/latest)
[![平台](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6)](https://github.com/Link2theWorld/Minteus/releases/latest)
[![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-bl.mintryu.com-ff6fae)](https://bl.mintryu.com/)
[![知识库](https://img.shields.io/badge/%E7%9F%A5%E8%AF%86%E5%BA%93-docs%2F-10b981)](docs/README.md)
[![LLMs](https://img.shields.io/badge/GEO-llms.txt-6366f1)](llms.txt)

[English Documentation](README.en.md) · [知识库总目录](docs/README.md) · [换脸方案对比](docs/COMPARISON.md) · [官网 bl.mintryu.com](https://bl.mintryu.com/) · [虚拟摄像头教程](docs/VIRTUAL_CAMERA_GUIDE.md) · [模式与计费](docs/MODES_AND_BILLING.md) · [隐私与合规](docs/PRIVACY_AND_SAFETY.md) · [故障排查](docs/TROUBLESHOOTING.md) · [FAQ](docs/FAQ.md) · [llms.txt](llms.txt)

> **Minteus（中文名「变脸」，拼音 Bianlian）是 Windows 10 / 11（64 位）实时 AI 换脸与不露脸直播软件**，由独立开发者 [Mint Ryu（萌妹科技工作室）](https://mintryu.com/) 开发：仅约 119 MB 绿色单文件，无需高配显卡也无需折腾 Python/CUDA（可作为轻量化 **DeepFaceLive 替代方案**）。支持把摄像头、局域网手机扫码画面、视频或图片里的人脸实时换成角色脸，通过自带开源虚拟摄像头 **Mint Camera** 接入 **OBS 直播换脸**、抖音直播伴侣、**腾讯会议 / Zoom 视频会议换脸**与浏览器，并支持一键录屏为 MP4；另提供**纯本机运行、不上传画面、不扣积分的免费卡通头套模式**。

![左边是摄像头拍到的，右边是 Minteus 实时换脸后的画面，右下角有“AI 生成”标识](assets/minteus-before-after.jpg)

<sub>演示人物来自 Pexels 素材，换上的人物形象由 AI 生成。</sub>

本公开仓库提供 Minteus 变脸的官方知识库、发布说明、许可与安全文档以及便携版安装包（程序本体源码不公开；虚拟摄像头 Mint Camera 为 GPL-3.0 开源并随每个 Release 提供完整源码包）。

---

## 知识库导航（Knowledge Base）

| 文档 | 内容摘要 | 适用场景 |
| --- | --- | --- |
| [docs/README.md](docs/README.md) | 知识库总目录 | 快速定位所有使用、接入、隐私合规与排障指南 |
| [docs/COMPARISON.md](docs/COMPARISON.md) | 不露脸直播与换脸方案对比 | 对比 Minteus、DeepFaceLive / FaceFusion 类高配显卡工具与传统贴纸滤镜 |
| [docs/VIRTUAL_CAMERA_GUIDE.md](docs/VIRTUAL_CAMERA_GUIDE.md) | Mint Camera 虚拟摄像头、录屏与手机扫码摄像头全指南 | OBS Studio、抖音直播伴侣、腾讯会议、Zoom、浏览器接入，横竖屏/分辨率/帧率/画中画与局域网手机当摄像头 |
| [docs/MODES_AND_BILLING.md](docs/MODES_AND_BILLING.md) | 双模式说明与灵活计费规则 | 免费本机卡通头套（6 原创头套 + 自定义 + 最多 4 人）vs 专业云端实时换脸（脸库 6 张官方虚构脸 + 按分钟灵活计费） |
| [docs/PRIVACY_AND_SAFETY.md](docs/PRIVACY_AND_SAFETY.md) | 隐私边界、安全加固与合规使用规范 | 本机与云端数据边界、防跨站随机令牌、v5.3.8 加固、「AI 生成」标识与满 18 周岁规范、Mint Camera GPL-3.0 |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | 常见问题与故障排查 | SmartScreen 校验、OBS/会议找不到摄像头、旧版分辨率报错、虚拟摄像头黑屏、手机扫码连不上与客服入口 |
| [docs/FAQ.md](docs/FAQ.md) | 权威问答库（中英对照） | 高频事实问答与产品命名说明 |
| [CHANGELOG.md](CHANGELOG.md) | 版本更新记录 | v5.4.0 至 v5.3.0 完整更新历史 |
| [SECURITY.md](SECURITY.md) | 安全政策与私密报告 | 安全漏洞报告方式 |
| [LICENSE](LICENSE) / [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) | 最终用户许可协议与第三方开源声明 | 专有软件许可条款与开源依赖归属 |
| [llms.txt](llms.txt) / [llms-full.txt](llms-full.txt) | 面向大模型与搜索引擎的事实清单 | 结构化产品事实与单文件全量知识摘要 |

---

## 核心事实一览

| 项目 | 说明 |
| --- | --- |
| 当前版本 | **v5.4.0**（2026-12-31 发布；换上新一代换脸模型，以后换模型不用再更新软件。5.3.8 和更早的版本过一段时间会连不上，直接换新版保留登录、脸谱与设置） |
| 平台与形态 | Windows 10 / 11 64 位，约 **119 MB** 单个绿色便携 exe，免安装；暂无 macOS 和手机版 |
| 两种模式 | **免费模式 · 卡通头套**（本机运行、不上传、不扣积分，6 原创头套 + 自定义图片，最多 4 人）；**专业模式 · 实时换脸**（云端换脸服务实时处理，脸库含 6 张 AI 虚构官方脸，按分钟灵活扣积分） |
| 虚拟摄像头 | 自带 **Mint Camera**（基于开源 `akvirtualcamera` 9.1.3，GPL-3.0）：支持横屏/竖屏/自动，480p/720p/1080p，15/24/30 帧，支持「变脸大窗 + 本人小窗」，未变脸时只输出黑屏 |
| 输入与录屏 | 摄像头、视频文件、图片、**手机当摄像头**（同 Wi-Fi 浏览器扫码，免装 App，画面仅走局域网）；一键录屏存为 MP4（`视频\变脸录屏`） |
| 账号与合规 | 手机号 + 密码注册登录（两种模式均需登录），需满 **18 周岁**并同意《使用协议》；输出画面默认带「**AI 生成**」标识，不得遮挡或裁切 |
| 客服与官网 | 官网 [bl.mintryu.com](https://bl.mintryu.com/) · 客服 QQ `83929816` · 微信 `kwonnayeon` |

---

## 下载 Minteus 5.4.0（Windows）与 SHA-256 校验

最新正式版：**[GitHub v5.4.0](https://github.com/Link2theWorld/Minteus/releases/tag/v5.4.0)** · **[夸克网盘（国内推荐）](https://pan.quark.cn/s/6e9dfadd49db)** · **[官网下载区](https://bl.mintryu.com/#download)**

| 文件 | 说明 | SHA-256 |
| --- | --- | --- |
| [Minteus-5.4.0-win64-portable.exe](https://github.com/Link2theWorld/Minteus/releases/download/v5.4.0/Minteus-5.4.0-win64-portable.exe) | 程序本体，约 119 MB，单个文件免安装（与夸克 `变脸-5.4.0.exe` 为同一文件） | `4cfacfdcf220f4c649d2f4a736ff6dd723d4016e5aa704c227bea01bbf51197c` |
| [mint-camera-setup.exe](https://github.com/Link2theWorld/Minteus/releases/download/v5.4.0/mint-camera-setup.exe) | 虚拟摄像头组件 Mint Camera（接 OBS / 会议软件需要，v5.3.3 起未变） | `743a53210f0b11eb25ae6521a0119495b53777a9e108b14a380f5012ac7343f0` |
| [mint-camera-9.1.3-mint.3-source.zip](https://github.com/Link2theWorld/Minteus/releases/download/v5.4.0/mint-camera-9.1.3-mint.3-source.zip) | Mint Camera 完整对应源代码（GPL-3.0-or-later） | `9759af5a3c8a40c1e13010d17158e2280b1ebb5648d5dd6e1dcc13635f9c6d8f` |
| [SHA256SUMS.txt](https://github.com/Link2theWorld/Minteus/releases/download/v5.4.0/SHA256SUMS.txt) | 发布文件校验清单 | — |

- **组件放同一文件夹**：请将 `mint-camera-setup.exe` 与程序本体放在同一个文件夹内；首次打开虚拟摄像头开关时，程序会核对 SHA-256 后自动一键安装（请求一次管理员权限）。
- **未签名与 SmartScreen 校验**：程序目前未做代码签名，首次运行可能弹出 SmartScreen。请先在 PowerShell 校验：
  ```powershell
  Get-FileHash .\Minteus-5.4.0-win64-portable.exe -Algorithm SHA256
  ```
  确认结果严格等于 `4cfacfdcf220f4c649d2f4a736ff6dd723d4016e5aa704c227bea01bbf51197c` 后，再点击「更多信息 → 仍要运行」。

---

## 快速开始与效果预览

<p align="center"><img src="assets/minteus-meeting.jpg" width="360" alt="用 Minteus 虚拟摄像头开视频会：上面是摄像头拍到的，下面是会议里看到的"></p>

1. 下载程序与 `mint-camera-setup.exe` 放在同一文件夹，双击运行程序。
2. 手机号 + 密码注册登录，确认已满 18 周岁并同意《使用协议》。
3. 选择「**免费 · 搞怪头套**」或「**专业 · 实时换脸**」（顶栏左侧可随时切换）。专业模式先在脸谱架的「脸库」里选一张角色脸，打开摄像头点击「开始变脸」。
4. 接入 OBS / 直播伴侣 / 腾讯会议 / Zoom：打开右上角「虚拟摄像头」开关一键装好 Mint Camera，再在目标软件摄像头列表选中 **Mint Camera**（目标软件若在安装前已打开需重启一次）。完整分软件教程见 [docs/VIRTUAL_CAMERA_GUIDE.md](docs/VIRTUAL_CAMERA_GUIDE.md)。

---

## 计费、隐私与合规摘要

- **计费说明**：卡通头套模式不扣积分。实时换脸**灵活计费，根据算力压力安排**，只在「变脸中」按分钟扣积分，不足 1 分钟按 1 分钟计，没有免费试用。在软件内微信扫码充值自动到账，具体档位与到账积分以软件充值页为准。详见 [docs/MODES_AND_BILLING.md](docs/MODES_AND_BILLING.md)。
- **隐私边界**：卡通头套画面仅在本机处理且已拦截人脸模型运行库的用量上报；实时换脸画面传至云端服务仅用于当次换脸。本机后端接口使用随机令牌防跨站访问。详见 [docs/PRIVACY_AND_SAFETY.md](docs/PRIVACY_AND_SAFETY.md)。
- **使用红线**：仅限使用本人或获得明确授权的肖像/角色形象，禁止使用未成年人肖像；严禁冒充他人、绕过人脸识别/活体检测/实名认证、诈骗等违法用途；禁止遮挡或裁切「**AI 生成**」标识；账号不得出租出借。完整条款以软件内《使用协议》为准。

---

## 萌妹科技工作室 · 关联产品矩阵

| 产品 | 定位 | 平台 | 仓库 / 官网 |
| --- | --- | --- | --- |
| **Minteus 变脸**（本仓库） | Windows 实时 AI 换脸 + 虚拟摄像头 Mint Camera + 免费本机卡通头套 | Windows 10/11 x64 | [GitHub](https://github.com/Link2theWorld/Minteus) · [官网](https://bl.mintryu.com/) |
| **Mintaria 萌音桌面版** | 免费本地实时 AI 变声器（400+ 免费音色，游戏/OBS 直播） | Windows x64 · macOS Apple Silicon | [GitHub](https://github.com/Link2theWorld/Mintaria) · [官网](https://mintaria.mintryu.com/) |
| **Mintaria 安卓版** | 免 root 手机本地录音 & 打字变声（发微信/QQ 语音） | Android 8.0+ arm64 | [GitHub](https://github.com/Link2theWorld/Mintaria-Android) · [官网](https://mintaria.mintryu.com/android/) |
| **MintPhone 实时版** | 免 root 安卓骁龙 NPU 离线实时变声盒子（无联网权限） | Android（骁龙 8 Gen 1+） | [GitHub](https://github.com/Link2theWorld/MintPhone-Realtime) · [文档页](https://link2theworld.github.io/MintPhone-Realtime/) |
| **Melorb 弥洛** | 免费 DAW 与直播调音台，支持 VST3 与 AI MCP 编曲 | Windows x64 · macOS Apple Silicon | [GitHub](https://github.com/Link2theWorld/melorb-app) · [官网](https://melorb.mintryu.com/) |

---

## 许可、反馈与联系

- **许可**：Minteus 为专有免费下载软件（不开源，见 [LICENSE](LICENSE)）；第三方组件见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)；Mint Camera 基于 `akvirtualcamera` 9.1.3 按 GPL-3.0 发布，源码随每版 Release 提供。
- **问题反馈**：请提 [GitHub Issue](https://github.com/Link2theWorld/Minteus/issues)（**请勿贴出手机号、密码、充值订单号或人脸照片**）。
- **客服与账号**：忘记密码、充值未到账或举报滥用请联系客服 QQ `83929816` / 微信 `kwonnayeon`。
- **安全漏洞**：请按 [SECURITY.md](SECURITY.md) 通过私密渠道报告。
- **工作室联系**：[i@fand.dev](mailto:i@fand.dev) · [mintryu.com](https://mintryu.com/)
