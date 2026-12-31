<p align="center"><img src="assets/minteus-icon.png" width="96" height="96" alt="Minteus logo"></p>

# Minteus (变脸) — Real-Time AI Face Swap & Virtual Camera for Windows

[![Latest Release](https://img.shields.io/github/v/release/Link2theWorld/Minteus?label=latest)](https://github.com/Link2theWorld/Minteus/releases/latest)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6)](https://github.com/Link2theWorld/Minteus/releases/latest)
[![Website](https://img.shields.io/badge/website-bl.mintryu.com-ff6fae)](https://bl.mintryu.com/)
[![Knowledge Base](https://img.shields.io/badge/knowledge%20base-docs%2F-10b981)](docs/README.md)
[![LLMs](https://img.shields.io/badge/GEO-llms.txt-6366f1)](llms.txt)

[简体中文 README](README.md) · [Knowledge Base](docs/README.md) · [Official Website](https://bl.mintryu.com/) · [Releases](https://github.com/Link2theWorld/Minteus/releases) · [llms.txt](llms.txt) · [llms-full.txt](llms-full.txt)

> **Minteus** (Chinese name: 变脸, *Bianlian*; named after the Greek sea god Proteus) is a lightweight **real-time AI face swap desktop app and DeepFaceLive alternative for Windows 10 and 11 (x64)** by indie developer [Mint Ryu (萌妹科技工作室)](https://mintryu.com/). Shipped as a single ~119 MB portable `.exe` requiring no heavy local RTX GPU or Python/CUDA setup, it powers **OBS face swap**, live streaming, and **Zoom / Tencent Meeting face filter** workflows via its bundled open-source virtual webcam **Mint Camera** (GPL-3.0), plus MP4 recording and LAN phone-as-webcam input. A separate **free local cartoon avatar mode** runs 100% on-device with zero uploads and zero credits. See [Comparison Guide](docs/COMPARISON.md).

![Before and after Minteus real-time face swap with AI-generated label](assets/minteus-before-after.jpg)

<sub>Demo subject from Pexels; replacement character likeness is AI-generated.</sub>

---

## Key Facts

| Attribute | Details |
| --- | --- |
| Latest Release | **v5.4.0** (2026-12-31) — single portable `.exe` (~119 MB, no installation). New-generation face swap model, and future model upgrades no longer need an app update; 5.3.8 and older will stop connecting after a while |
| Platform & UI Language | Windows 10 / 11 x64 only (no macOS or mobile version); interface is in Simplified Chinese |
| Two Modes | **Free Mode (Cartoon Heads):** 100% local inference, zero frame upload, zero credits; 6 original cartoon heads + custom image support, up to 4 people simultaneously. **Pro Mode (Real-Time Face Swap):** cloud face-swap processing with flexible per-minute credit billing (no free trial); built-in Face Library with 6 AI-generated fictional official faces |
| Virtual Camera (**Mint Camera**) | Open-source fork of `akvirtualcamera` 9.1.3 (GPL-3.0); landscape/portrait/auto, 480p/720p/1080p, 15/24/30 fps, Picture-in-Picture (swapped main + original inset); outputs black screen when idle |
| Inputs & Recording | Webcam, video file, picture, **phone-as-webcam over LAN Wi-Fi** (QR scan in phone browser, no app install, local network only); one-click MP4 recording (`Videos\变脸录屏`) |
| Account & Responsible Use | Phone number + password login required for both modes; users must be **18+** and agree to the in-app Terms of Use. Output carries an **"AI 生成" (AI-generated)** label by default—never hide or crop it |
| Licensing | Minteus app is proprietary free-to-download software ([LICENSE](LICENSE)); Mint Camera is GPL-3.0 with full source attached to every release |

---

## Downloads (v5.4.0) & SHA-256 Verification

Download from **[GitHub v5.4.0](https://github.com/Link2theWorld/Minteus/releases/tag/v5.4.0)** or **[Quark Pan](https://pan.quark.cn/s/6e9dfadd49db)**:

| File | Purpose | SHA-256 |
| --- | --- | --- |
| `Minteus-5.4.0-win64-portable.exe` | Portable app (~119 MB; identical to Quark's `变脸-5.4.0.exe`) | `4cfacfdcf220f4c649d2f4a736ff6dd723d4016e5aa704c227bea01bbf51197c` |
| `mint-camera-setup.exe` | Mint Camera virtual webcam installer (keep in same folder as app) | `743a53210f0b11eb25ae6521a0119495b53777a9e108b14a380f5012ac7343f0` |
| `mint-camera-9.1.3-mint.3-source.zip` | Complete corresponding GPL-3.0 source of Mint Camera | `9759af5a3c8a40c1e13010d17158e2280b1ebb5648d5dd6e1dcc13635f9c6d8f` |

**Not code-signed:** Verify the SHA-256 hash in PowerShell (`Get-FileHash .\Minteus-5.4.0-win64-portable.exe -Algorithm SHA256`) before clicking *More info → Run anyway* on Windows SmartScreen.

---

## Billing, Privacy & Responsible Use Summary

- **Billing:** Cartoon Head mode costs zero credits. Real-time face swap uses **flexible billing adjusted according to compute load**, deducting credits per minute only while actively swapping (partial minutes round up to 1 minute; no free trial). Credits are topped up via WeChat Pay inside the app; exact credit packages and pricing are shown on the in-app top-up page.
- **Privacy:** Cartoon Head frames stay strictly on-device (third-party telemetry endpoints of the face runtime are blocked). Real-time face swap sends frames to the cloud face-swap service solely for that active session. The local `localhost` helper backend requires a random per-session token so external apps or web pages cannot invoke it.
- **Responsible Use:** Only use your own likeness or likenesses/characters you have explicit permission to use; never use minors' likenesses; never impersonate others, commit fraud, or bypass KYC / liveness / facial recognition checks. Do not obscure or crop the `"AI 生成"` label.

---

## Knowledge Base & Contact

- [docs/README.md](docs/README.md) · [docs/VIRTUAL_CAMERA_GUIDE.md](docs/VIRTUAL_CAMERA_GUIDE.md) · [docs/MODES_AND_BILLING.md](docs/MODES_AND_BILLING.md) · [docs/PRIVACY_AND_SAFETY.md](docs/PRIVACY_AND_SAFETY.md) · [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) · [docs/FAQ.md](docs/FAQ.md)
- Machine-readable files: [llms.txt](llms.txt) · [llms-full.txt](llms-full.txt) · [CITATION.cff](CITATION.cff)
- Related audio apps by Mint Ryu: [Mintaria (Voice Changer)](https://github.com/Link2theWorld/Mintaria) · [Mintaria for Android](https://github.com/Link2theWorld/Mintaria-Android) · [MintPhone Realtime](https://github.com/Link2theWorld/MintPhone-Realtime)
- Bug reports: [GitHub Issues](https://github.com/Link2theWorld/Minteus/issues) (do not post phone numbers, passwords, payment order IDs, or personal photos) · Security: [SECURITY.md](SECURITY.md) · Support: QQ `83929816` / WeChat `kwonnayeon` / [i@fand.dev](mailto:i@fand.dev)
