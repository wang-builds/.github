<div align="center">

# Wang Builds · Native & AI Systems Lab

**专注 AI Agent 可靠性工作流、文档智能引擎与纯原生端侧效率软件**  
*Focused on deterministic-first AI Agent pipelines, production MCP servers, and ultra-lightweight macOS/iOS native tools.*

[![GitHub](https://img.shields.io/badge/GitHub-wang--builds-0f172a?style=for-the-badge&logo=github)](https://github.com/wang-builds)
[![Homebrew Tap](https://img.shields.io/badge/Homebrew-wang--builds%2Ftap-fbb040?style=for-the-badge&logo=homebrew&logoColor=white)](https://github.com/wang-builds/homebrew-tap)
[![Platform](https://img.shields.io/badge/Stack-Python_%2B_Swift_6_%2B_MCP-2563eb?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/wang-builds/docaudit-agent)
[![Contact](https://img.shields.io/badge/Email-a3152557994%40gmail.com-10b981?style=for-the-badge&logo=gmail&logoColor=white)](mailto:a3152557994@gmail.com)

</div>

---

## Core Engineering Releases (精选代表作)

### 1. [DocAudit-Agent](https://github.com/wang-builds/docaudit-agent) — Hybrid Deterministic + AI Document Auditor & MCP Server ([Live Demo](https://wang-builds.github.io/docaudit-agent/))
- **OOXML AST + 6 Deterministic Auditors**: Parses `.docx` archives cleanly across split `<w:r>/<w:t>` XML runs and merged `gridSpan`/`vMerge` tables to catch RMB fen-level mismatches, column sum conflicts, header/footer template leaks, date inversions, and dangling table references in **1.84 ms P95**.
- **Schema-Guided State Machine + MCP `stdio`**: Reduces LLM context budget by **44.98%** via selective clause packing, enforces JSON schema self-repair retries + verbatim evidence grounding (`39/39 pytest passing`, `48-doc F1 100%` vs `54.55%` naive regex baseline), and ships with a zero-upload browser sandbox.

### 2. [CutWord · 剪字](https://github.com/wang-builds/cutword) — 2.2 MB Native On-Device Video Silence & Filler Cutter (`macOS 14+`)
- **Zero-Dependency Native Engine**: Built in pure **Swift 6** on top of `AVFoundation`, `VideoToolbox`, and on-device speech recognition — **2.2 MB `.dmg`**, `0` Python runtime, `0` cloud upload.
- **Acoustic + Lexical Precision**: Automatically trims dead air (`120ms` breath room + `8ms` anti-pop crossfade), strips filler words (`嗯/啊/那个`), and exports burned-in MP4, calibrated `.srt`, or DaVinci/FCP `FCPXML v1.10`, plus `cutword` headless batch CLI.

```bash
brew install --cask --no-quarantine wang-builds/tap/cutword
```

### 3. Production iOS Apps on Apple App Store (174 Regions)
- End-to-end Swift / StoreKit 2 / Live Activity / On-Device Vision commercial apps live on the App Store, including [**WaitCam**](https://a3152557994-ship-it.github.io/waitcam/) (Dynamic Island 12h film camera) and [**PureScan**](https://apps.apple.com/us/app/id6837347918) (0.3s offline ingredient OCR scanner).

---

## Engineering Stack

- **AI Agent & Backend**: Python (`Asyncio`), OOXML AST, Model Context Protocol (`stdio` JSON-RPC 2.0), Schema-Guided Structured Output, Cloudflare Workers + `Ed25519`, SQLite
- **Native & Client**: Swift 6, AppKit / SwiftUI, `AVFoundation`, `Vision`, `StoreKit 2`, Dynamic Island Live Activities

---

## Collaboration & Engineering Opportunities (技术交流与招聘)

Open to **AI Application / Agent Workflow / Python Automation Engineering roles** and focused custom builds:

- 📬 **Email**: `a3152557994@gmail.com`
