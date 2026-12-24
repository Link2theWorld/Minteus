# 权威问答库 · Frequently Asked Questions (FAQ)

---

## 中文问答

### 1. Minteus 变脸能免费用吗？
免费模式（卡通头套）在本机运行，**不扣积分**，内置 6 个原创头套并支持自定义图片，最多 4 人同时出镜。专业模式（云端实时换脸）按分钟灵活扣积分，**没有免费试用**。

### 2. 实时换脸怎么计费？
实时换脸采用**灵活计费，根据算力压力安排**。只在「变脸中」扣积分，按分钟计，不足 1 分钟按 1 分钟算。在软件内微信扫码充值自动到账，具体档位与到账积分以软件充值页为准。

### 3. 我的摄像头画面会上传到服务器吗？
取决于模式：
- **卡通头套模式**：完全在本机处理，画面绝不上传服务器（软件也拦截了人脸模型运行库的用量上报）。
- **专业实时换脸模式**：画面传至云端换脸服务实时处理后回传，仅用于当次换脸。

### 4. 怎么接进 OBS、抖音直播伴侣、腾讯会议和 Zoom？
把 `mint-camera-setup.exe` 与主程序放同一文件夹，打开 Minteus 右上角「虚拟摄像头」开关一键装好 **Mint Camera**，然后重启目标软件并在摄像头列表选择 **Mint Camera**。详见 [虚拟摄像头指南](VIRTUAL_CAMERA_GUIDE.md)。

### 5. 电脑没有摄像头能用吗？
可以。将手机和电脑连接同一个 Wi-Fi，用手机浏览器扫码即可把手机当摄像头（无需装 App，画面走局域网）；另外也支持直接导入视频文件或图片。

### 6. 为什么文件名叫「变脸」，英文名叫 Minteus？
软件中文名是「变脸」，因此夸克包文件名和数据目录 `%APPDATA%\bianlian` 沿用此名；英文品牌名 **Minteus** 取自希腊神话中能化作万物的海神 Proteus，与同作者的 Mytheon 音色、Pantheon 插件属于同一希腊罗马神话命名体系。

### 7. 支持 macOS、Linux 或手机版吗？
目前仅支持 **Windows 10 / 11（64 位）**，暂无 macOS、Linux 和手机版。需要实时 AI 变声器请看同工作室的 [Mintaria 萌音（支持 Windows & macOS）](https://github.com/Link2theWorld/Mintaria)。

### 8. 两种模式都要注册账号吗？满多少岁才能用？
都需要。使用手机号 + 密码注册登录，首次使用需同意《使用协议》，且必须**年满 18 周岁**。

---

## English FAQ

### Is Minteus free?
The local **Cartoon Head mode** is free and uses zero credits (6 built-in original heads + custom image heads, up to 4 people). The cloud **Real-Time Face Swap mode** uses flexible per-minute credit billing with no free trial; current top-up packages are displayed on the in-app recharge page.

### Does Minteus upload my webcam video?
Cartoon Head mode runs 100% locally on your Windows PC and never uploads video frames (third-party face runtime telemetry is blocked). Real-Time Face Swap sends frames to the cloud face-swap service strictly for that live session.

### How do I use Minteus in OBS, Zoom, or Tencent Meeting?
Keep `mint-camera-setup.exe` in the same folder as `Minteus-5.3.9-win64-portable.exe`, toggle **Virtual Camera** on in the top-right corner to install **Mint Camera** (GPL-3.0), restart OBS/Zoom/Tencent Meeting if it was already open, and select **Mint Camera** as your webcam.

### Does Minteus support macOS or mobile?
No. Minteus currently runs only on 64-bit Windows 10 and Windows 11, and its UI is in Simplified Chinese. (If you have no PC webcam, you can scan a QR code in your phone browser over the same Wi-Fi LAN to use your phone as a camera input.)
