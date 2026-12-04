<p align="center"><img src="assets/minteus-icon.png" width="96" height="96" alt="Minteus 变脸图标"></p>

# Minteus 变脸：Windows 实时 AI 换脸软件（虚拟摄像头 · OBS 直播 · 视频会议）

Minteus（中文名“变脸”）是 Windows 10 和 11 上的实时 AI 换脸软件。摄像头、手机、视频或图片里的人脸会实时换成你选的角色脸，通过自带的虚拟摄像头 Mint Camera 接进 OBS、抖音直播伴侣、腾讯会议、Zoom 和浏览器，也能直接录屏成 MP4。另有一个在本机运行、不扣积分的卡通头套模式。

官网：<https://bl.mintryu.com/> · [发布页](https://github.com/Link2theWorld/Minteus/releases/latest) · [English](#english)

![左边是摄像头拍到的，右边是 Minteus 实时换脸后的画面，右下角有“AI 生成”标识](assets/minteus-before-after.jpg)

演示人物来自 Pexels 素材，换上的人物形象由 AI 生成。

## 下载 Minteus 5.3.7（Windows）

| 文件 | 说明 |
|---|---|
| [Minteus-5.3.7-win64-portable.exe](https://github.com/Link2theWorld/Minteus/releases/download/v5.3.7/Minteus-5.3.7-win64-portable.exe) | 程序本体，约 78 MB，单个文件，不用安装，双击运行 |
| [mint-camera-setup.exe](https://github.com/Link2theWorld/Minteus/releases/download/v5.3.7/mint-camera-setup.exe) | 虚拟摄像头组件 Mint Camera，要接进 OBS、会议软件时才需要 |
| [SHA256SUMS.txt](https://github.com/Link2theWorld/Minteus/releases/download/v5.3.7/SHA256SUMS.txt) | 发布文件的 SHA-256 |
| [mint-camera-9.1.3-mint.3-source.zip](https://github.com/Link2theWorld/Minteus/releases/download/v5.3.7/mint-camera-9.1.3-mint.3-source.zip) | Mint Camera 的完整源代码（GPL-3.0） |

国内下载慢可以用夸克网盘：<https://pan.quark.cn/s/fdbe2167e3e9>。网盘里的 `变脸-5.3.7.exe` 和这里的 `Minteus-5.3.7-win64-portable.exe` 是同一个文件，SHA-256 一样。

**把 `mint-camera-setup.exe` 和程序放在同一个文件夹里。** 第一次打开虚拟摄像头开关时，程序会在这个文件夹里找它、核对 SHA-256，然后一键安装（Windows 会请求一次管理员权限）。

**程序没有代码签名。** 第一次运行时 Windows SmartScreen 多半会提示“Windows 已保护你的电脑”。先核对文件：在 PowerShell 里进到下载的文件夹，运行

```powershell
Get-FileHash .\Minteus-5.3.7-win64-portable.exe -Algorithm SHA256
```

结果应当是 `b10a83afa07354d5ed99e5def37650aabf99959c7ab26b2eabfa83b7fb962c27`。对得上，再点“更多信息”和“仍要运行”。校验值只能证明文件和发布页上的一样，证明不了是谁构建的。

系统要求：Windows 10 或 11，64 位。实时换脸要联网；卡通头套模式登录后在本机运行。没有 macOS 和手机版。

## 能做什么

**两种模式**

- **专业模式 · 实时换脸**：画面传到云端换脸服务处理后传回，按分钟扣积分。脸在程序自带的“脸库”里选，现在有 6 张官方脸（AI 生成的虚构形象，不对应任何真人），点一张就能用。
- **免费模式 · 卡通头套**：本机的人脸模型找到脸，戴上卡通头套。画面只在本机处理，不上传，不扣积分。内置 6 个原创头套，也能用自己的图片做头套，最多同时 4 个人。

**输出**

- **虚拟摄像头 Mint Camera**：OBS、抖音直播伴侣、腾讯会议、Zoom、浏览器的摄像头列表里选 Mint Camera。可选横屏、竖屏或自动，480p / 720p / 1080p，15 / 24 / 30 帧，还能“变脸大窗 + 本人小窗”。没在变脸时只送黑屏。
- **录屏**：一键存成 MP4，放在 `视频\变脸录屏`。

**输入**

- 摄像头、视频文件、图片。
- **手机当摄像头**：手机和电脑连同一个 Wi-Fi，用手机浏览器扫码，不用装 App。画面只在局域网里走。

<p align="center"><img src="assets/minteus-meeting.jpg" width="360" alt="用 Minteus 虚拟摄像头开视频会：上面是摄像头拍到的，下面是会议里看到的"></p>

## 快速开始

1. 下载程序和 `mint-camera-setup.exe`，放进同一个文件夹，双击程序。
2. 用手机号和密码注册、登录，同意《使用协议》（满 18 周岁才能使用）。
3. 选“免费 · 搞怪头套”或“专业 · 实时换脸”，之后顶栏左边随时切换。专业模式先在脸谱架的“脸库”里选一张脸，再打开摄像头，点“开始变脸”。
4. 要在别的软件里用：打开右上角的“虚拟摄像头”开关，按提示装好 Mint Camera，再到 OBS、会议软件的摄像头列表里选 **Mint Camera**。

## 价格

- 卡通头套模式不扣积分。
- 实时换脸灵活计费，根据算力压力安排。只在“变脸中”扣积分，按分钟计，不足 1 分钟按 1 分钟算。没有免费试用。在软件里充值积分，每个档位到账多少积分，充值页上写着。
- 在软件里微信扫码充值，付完自动到账。档位和价格以软件充值页为准。

## 隐私和数据

- 头套模式的画面只在本机处理。人脸模型的运行库会尝试上报用量统计，程序把这个地址拦掉了，头套模式不向外网发画面。
- 实时换脸要把画面传到云端换脸服务，只用于这一次换脸。
- 账号、积分和用量记录保存在我们的授权服务上，用于计费、对账和处理纠纷，具体见软件里的《使用协议》。
- 程序在本机 `localhost` 跑一个只给自己窗口用的后端，接口要随机令牌，其他程序和网页调不了。手机当摄像头的局域网服务只在配对弹窗打开时监听。
- 数据文件夹在 `%APPDATA%\bianlian`，截图在 `图片\变脸截图`。

## 使用规则（摘要）

- 只能用本人的脸，或本人明确同意、你有权使用的肖像和角色形象；不能用未成年人的肖像。
- 禁止冒充他人、绕过人脸识别 / 活体检测 / 实名认证、诈骗等违法用途；账号不得出租、出借。
- 给别人看的画面要让对方知道是 AI 合成。画面默认带“AI 生成”标识，不得遮挡或裁掉。

完整条款以软件里的《使用协议》为准。

## 常见问题

**能免费用吗？** 卡通头套模式不扣积分。实时换脸按分钟扣积分，没有免费试用。

**画面会上传吗？** 头套模式只在本机处理。实时换脸要把画面传到云端换脸服务处理。

**OBS、直播伴侣、腾讯会议里怎么选？** 打开 Minteus 右上角的虚拟摄像头开关，装好 Mint Camera，在这些软件的摄像头列表里选 Mint Camera。软件在装组件前就开着的话，要重启它才能看到新摄像头。

**电脑没有摄像头怎么办？** 手机和电脑连同一个 Wi-Fi，扫码把手机当摄像头。也可以用视频或图片。

**要注册账号吗？** 要。手机号 + 密码，两种模式都要登录。忘记密码联系客服，客服方式在软件和官网里。

**为什么文件名是“变脸”？** 中文名叫变脸，程序文件和数据文件夹沿用这个名字；英文品牌名 Minteus 取自希腊神话里能变成任何模样的海神 Proteus。

**支持苹果电脑吗？** 目前只有 Windows 10 / 11 的 64 位版本。

## 反馈和安全问题

- 用不了、报错：在 [Issues](https://github.com/Link2theWorld/Minteus/issues) 里提，**不要贴手机号、密码和充值订单号**。
- 安全漏洞：请按 [SECURITY.md](SECURITY.md) 私下报告，不要公开发 Issue。

## 许可

- Minteus 是免费下载的专有软件，不开源，见 [LICENSE](LICENSE)。这个仓库只放发布说明和安装包，不含程序源代码。
- 用到的第三方组件和它们的许可见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。
- 虚拟摄像头 Mint Camera 是开源项目 [akvirtualcamera](https://github.com/webcamoid/akvirtualcamera) 9.1.3 的修改版，按 GPL-3.0 发布，完整源代码在每个版本的发布页里。

## 同一作者的其他软件

- [Mintaria 萌音](https://github.com/Link2theWorld/Mintaria)：Windows 免费实时 AI 变声器
- 全部产品：<https://mintryu.com/>

---

## English

**Minteus** (Chinese name 变脸, *Bianlian*) is a real-time AI face swap app for Windows 10 and 11 (x64). It swaps the face in your webcam, phone camera, video file or picture with a character face in real time, and sends the result to OBS, streaming tools, Zoom, Tencent Meeting and browsers through its own virtual camera, **Mint Camera**. It can also record to MP4. A free mode puts cartoon heads on faces locally, without uploading anything.

- **Download:** [Minteus-5.3.7-win64-portable.exe](https://github.com/Link2theWorld/Minteus/releases/download/v5.3.7/Minteus-5.3.7-win64-portable.exe) (portable, no installation) and [mint-camera-setup.exe](https://github.com/Link2theWorld/Minteus/releases/download/v5.3.7/mint-camera-setup.exe) (virtual camera component). Keep both in the same folder. SHA-256 sums are in [SHA256SUMS.txt](https://github.com/Link2theWorld/Minteus/releases/download/v5.3.7/SHA256SUMS.txt).
- **Not code-signed.** SmartScreen will probably warn. Check the SHA-256 with `Get-FileHash`, then choose *More info* and *Run anyway*.
- **Two modes:** cloud face swap (needs an account and credits, billed per minute, no free trial) and local cartoon heads (free, processed on your PC).
- **Account:** phone number and password; you must be 18 or older and accept the terms of use in the app. The interface is in Simplified Chinese only.
- **Responsible use:** only use your own face, or likenesses you have the right to use. Do not impersonate anyone or bypass identity checks. Output carries an "AI 生成" (AI-generated) label by default; do not hide it.
- **Licence:** Minteus is proprietary freeware ([LICENSE](LICENSE)). Mint Camera is a modified build of akvirtualcamera 9.1.3 under GPL-3.0; its full source is attached to every release.

Website: <https://bl.mintryu.com/>

## 联系 · Contact

问题和建议请提 [Issue](https://github.com/Link2theWorld/Minteus/issues)，也欢迎 Pull Request；其他事情请发邮件到 [i@fand.dev](mailto:i@fand.dev)。

Questions and suggestions: open an [issue](https://github.com/Link2theWorld/Minteus/issues); pull requests are welcome. Anything else: [i@fand.dev](mailto:i@fand.dev).
