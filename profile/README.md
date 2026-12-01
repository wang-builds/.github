<div align="center">

# Wang Builds · Yang He (贺洋)

**专注 AI 协同应用交付、长文档规则校验工具与纯原生端侧效率软件**  
*Maintainer / 独立开发者：**贺洋 (Yang He)** · GitHub 个人号：**[@a3152557994-ship-it](https://github.com/a3152557994-ship-it)** · Apple App Store 实名开发者：**Yang He***

[![GitHub](https://img.shields.io/badge/GitHub-wang--builds-0f172a?style=for-the-badge&logo=github)](https://github.com/wang-builds)
[![Maintainer](https://img.shields.io/badge/Maintainer-Yang_He_(%E8%B4%BA%E6%B4%8B)-0284c7?style=for-the-badge)](https://github.com/a3152557994-ship-it)
[![Homebrew Tap](https://img.shields.io/badge/Homebrew-wang--builds%2Ftap-fbb040?style=for-the-badge&logo=homebrew&logoColor=white)](https://github.com/wang-builds/homebrew-tap)
[![Platform](https://img.shields.io/badge/Stack-Python_%2B_Swift_6_%2B_MCP-2563eb?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/wang-builds/docaudit-agent)
[![Contact](https://img.shields.io/badge/Email-a3152557994%40gmail.com-10b981?style=for-the-badge&logo=gmail&logoColor=white)](mailto:a3152557994@gmail.com)

</div>

---

## Core Engineering Releases (精选独立交付作品)

### 1. [DocAudit-Agent](https://github.com/wang-builds/docaudit-agent) — 长文档混合 AI 审查与规则排雷工作台 ([Live Demo](https://wang-builds.github.io/docaudit-agent/))
- **确定性规则 + AI 协同审查**：面向招投标书、工程检测报告与商务合同，先用零依赖 `.docx` 结构解析器 + 6 大确定性校验规则拦截金额大写分位错、表格加总误差、页眉编号串档、日期倒挂与悬空表号（**1.84 ms P95**），再裁剪高风险段落交结构化 AI 复核。
- **可量化与免安装实测**：LLM 上下文缩减 **44.98%**，带原文证据防幻觉校验（`39/39 pytest passing`，48 份基准样本召回 **100%** vs 普通正则基线 `37.5%`），提供浏览器零上传交互工作台。

### 2. [CutWord · 剪字](https://github.com/wang-builds/cutword) — 2.2 MB macOS 本地离线文字剪口播软件 (`macOS 14+`)
- **Zero-Dependency Native Engine**: 纯 **Swift 6** 基于系统 `AVFoundation`、`VideoToolbox` 与离线语音识别框架构建 —— **安装包仅 2.2 MB**，0 Python、0 云端上传。
- **声学 + 口语精剪**：自动裁掉冷场静音停顿（保留 `120ms` 呼吸留白与 `8ms` 平滑过渡），剔除 `嗯/啊/那个` 口癖与重录废句，一键导出烧录字幕 MP4、`.srt` 或 DaVinci/FCP `FCPXML`，内置 `cutword` 无头批量 CLI。

```bash
brew install --cask --no-quarantine wang-builds/tap/cutword
```

### 3. Production iOS Apps on Apple App Store（开发者实名：`Yang He`）
- 个人独立完成并过审上架 4 款 iOS 应用：[**WaitCam · 等片相机**](https://apps.apple.com/app/id6837624010)、[**PureScan · 配料照妖镜**](https://apps.apple.com/app/id6837347918)、[**CleanShield · 净盾**](https://apps.apple.com/app/id6836843272)、[**CupSnap · 贴一杯**](https://apps.apple.com/app/id6837625024)。
- 以及 2 款浏览器零上传效率工具：[**IslandPrompter · 灵动提词**](https://github.com/wang-builds/island-prompter)（[在线即用](https://wang-builds.github.io/island-prompter/)）与 [**PaperClean · 净卷宝**](https://github.com/wang-builds/paper-clean)（[在线即用](https://wang-builds.github.io/paper-clean/)）。

---

## Engineering Stack

- **AI 协同研发与自动化交付**: Python、`.docx` 结构化解析、MCP (`stdio`) 工具封装、SQLite、Linux / 办公系统部署排障
- **原生端与前端工具**: Swift 6 (`AVFoundation` / `Vision` / `StoreKit 2`)、HTML5 浏览器本地交互沙盒

---

## Maintainer Verification & Contact (身份互证与联系)

- **维护者实名**：**贺洋 (`Yang He`)** · Personal GitHub: [@a3152557994-ship-it](https://github.com/a3152557994-ship-it) · Apple App Store 实名开发者：**Yang He**
- 📬 **常用邮箱**：`a3152557994@gmail.com` / `3152557994@qq.com`（欢迎技术交流与求职面试核验）
