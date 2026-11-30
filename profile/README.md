<div align="center">

# Wang Builds · Native & AI Systems Lab

**专注纯原生端侧工程、多账号隔离基础设施与 AI Agent 生产级工作流**  
* focused on ultra-lightweight macOS/iOS native tools, isolated browser runtimes, and production MCP servers.*

[![GitHub](https://img.shields.io/badge/GitHub-wang--builds-0f172a?style=for-the-badge&logo=github)](https://github.com/wang-builds)
[![Homebrew Tap](https://img.shields.io/badge/Homebrew-wang--builds%2Ftap-fbb040?style=for-the-badge&logo=homebrew&logoColor=white)](https://github.com/wang-builds/homebrew-tap)
[![Platform](https://img.shields.io/badge/macOS_%2F_iOS-Swift_6_%2B_MCP-2563eb?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/wang-builds/cutword)
[![Contact](https://img.shields.io/badge/Email-a3152557994%40gmail.com-10b981?style=for-the-badge&logo=gmail&logoColor=white)](mailto:a3152557994@gmail.com)

</div>

---

## Core Engineering Releases (精选代表作)

### 1. [CutWord · 剪字](https://github.com/wang-builds/cutword) — 2.2 MB Native On-Device Video Silence & Filler Cutter (`macOS 14+`)
- **Zero-Dependency Native Engine**: Built in pure **Swift 6** on top of `AVFoundation`, `VideoToolbox`, and on-device speech recognition — **2.2 MB `.dmg`**, `0` Python runtime, `0` cloud upload.
- **Acoustic + Lexical Precision**: Automatically trims dead air (preserving natural `120ms` breath room + `8ms` anti-pop crossfade), strips filler words (`嗯/啊/那个`), and exports burned-in MP4, calibrated `.srt`, or DaVinci/FCP `FCPXML v1.10`.
- **Headless CLI & Agent Skill**: Ships with `cutword` CLI for unattended folder-watched batch rough-cuts for MCNs and creator studios.

```bash
brew install --cask --no-quarantine wang-builds/tap/cutword
```

### 2. [ReplyRadar · 消息总管 v6.0](https://github.com/a3152557994-ship-it/tabpulse) — Multi-Account Cookie-Isolated Inbox & Offscreen AI MCP Runtime
- **Hardware-Bound Session Isolation**: Native macOS (`.dmg`) + Android (`.apk`) container workspace isolating **86+ platforms** with hardware-UUID `AES-256-GCM` encrypted cookie vaults (zero cross-account association).
- **0-Token Event-Driven MCP**: Headless background WebView worker (`tpb` CLI & `replyradar` MCP Server) + Cloudflare Workers `Ed25519` offline license gateway.

### 3. Production iOS Apps on Apple App Store (174 Regions)
- End-to-end Swift / StoreKit 2 / Live Activity / On-Device Vision commercial apps live on the App Store, including [**WaitCam**](https://a3152557994-ship-it.github.io/waitcam/) (Dynamic Island 12h film camera) and [**PureScan**](https://apps.apple.com/us/app/id6837347918) (0.3s offline ingredient OCR scanner).

---

## Engineering Stack

- **Native & Client**: Swift 6, AppKit / SwiftUI, AVFoundation, Vision, StoreKit 2, Live Activities, Android Kotlin
- **AI Agent & Automation**: Model Context Protocol (MCP), Playwright / Chromium CDP, Headless Workflow CLI
- **Edge & Infrastructure**: Cloudflare Workers, Durable Objects, WebCrypto `Ed25519`, SQLite, Webhook Licensing

---

## Collaboration & Custom Engineering (技术合作与岗位交流)

Open to **AI Application / Agent Engineering roles (Remote or Onsite)** and **focused B2B custom tool delivery** (unattended video rough-cut pipelines, multi-account isolated customer-support workspaces, internal RPA/MCP automation):

- 📬 **Email**: `a3152557994@gmail.com`
