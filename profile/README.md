<div align="center">

# Wang Builds · Yang He (贺洋)

**Practical AI Workflow Automation, Cross-Border ERP Tooling & Zero-Bloat Native Utilities**  
**专注可落地的 AI 自动化工作流、企业 ERP 数据对账工具与轻量原生效率软件**

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-在线作品集-10b981?style=for-the-badge)](https://wang-builds.github.io/portfolio/)
[![Maintainer](https://img.shields.io/badge/Maintainer-Yang_He_(%E8%B4%BA%E6%B4%8B)-0284c7?style=for-the-badge)](https://github.com/a3152557994-ship-it)
[![CrossFlow Sandbox](https://img.shields.io/badge/Live_Demo-CrossFlow_ERP-2563eb?style=for-the-badge)](https://wang-builds.github.io/crossflow-agent/)
[![DocAudit Sandbox](https://img.shields.io/badge/Live_Demo-DocAudit_Agent-6366f1?style=for-the-badge)](https://wang-builds.github.io/docaudit-agent/)

</div>

---

## 🚀 Flagship Open-Source & Live Projects / 核心开源与上线作品

### 1. [CrossFlow-Agent](https://github.com/wang-builds/crossflow-agent) — Cross-Border ERP SQL Reconciler & Feishu Alert Flow ([👉 Live Dashboard / 在线看板](https://wang-builds.github.io/crossflow-agent/))
- **EN**: ANSI-SQL (`LEFT JOIN` / `ROW_NUMBER` / `GROUP BY HAVING`) reconciliation engine detecting 6 high-risk ERP order, SKU mapping, margin, freight overage, refund-dispatched, and oversell anomalies (`12/12 pytest`), paired with local REST API, Dify/n8n workflow templates, and Feishu alert cards.
- **中文**：针对跨境多平台订单、SKU 成本表与海外仓运费账单，用兼容 MySQL/SQLite 的标准 SQL 秒级拦截重复导单、SKU 漏映射、毛利倒挂、运费抛重虚高、退款仍出库与超卖 6 类异常（16 行样本止损 `$231.54`，12/12 单测全绿），附零上传在线看板与 Dify/n8n 飞书告警模板。

### 2. [DocAudit-Agent](https://github.com/wang-builds/docaudit-agent) — Hybrid Contract & Tender Document Auditor ([👉 Live Sandbox / 在线试玩](https://wang-builds.github.io/docaudit-agent/))
- **EN**: Deterministic `.docx` OOXML parser + 6 financial/table/header/date rules (`100%` recall on 48-doc test suite, `39/39 pytest`) paired with context-pruned LLM clause review (`-45%` tokens) and MCP server support (`mcptry 86/100` & `Serverdex` listed).
- **中文**：面向招投标书与商务合同，先用 Python 拆解 Word 底层 XML 100% 拦下金额大小写错、表格算错、页眉串档等 6 类硬错，再交 AI 复核风险条款，省约 45% 调用成本；线上版获 [mcptry 86/100 评测](https://mcptry.com/servers/io.github.a3152557994-ship-it/bid-docx-checker) 与 [Serverdex 收录](https://serverdex.io/server/io-github-a3152557994-ship-it-bid-docx-checker)。

### 3. [CutWord · 剪字](https://github.com/wang-builds/cutword) — 2.2 MB Native macOS Talk-Video Editor & CLI
- **EN**: Pure Swift 6 native app & headless CLI for offline silence/filler removal (`-41%` redundant length), exporting subtitled MP4, `.srt`, and `FCPXML`. Distributed via Homebrew (`brew install --cask --no-quarantine wang-builds/tap/cutword`).
- **中文**：纯离线原生桌面端与命令行批处理工具（安装包仅 2.2 MB，素材不上传云端），自动识别静音气口、口癖与重录废话，一键导出字幕与剪辑工程。

### 4. Apple App Store & Multi-Platform Releases / 多平台审核上架矩阵（实名：`Yang He`）
- **4 Live iOS Apps (174 Storefronts)**: [**PureScan · 配料照妖镜**](https://apps.apple.com/hk/app/id6837347918) · [**CleanShield · 净盾**](https://apps.apple.com/hk/app/id6836843272) · [**WaitCam · 等片相机**](https://apps.apple.com/hk/app/id6837624010) · [**CupSnap · 贴一杯**](https://apps.apple.com/hk/app/id6837625024)
- **Web & Store Components**: `store-radar-apify-actor` (Apify Store) · Microsoft Edge Table Cleaner Extension · [**在线交互作品集**](https://wang-builds.github.io/portfolio/)

---

## 📬 Contact / 技术交流与全职机会

- 👤 **Author & Maintainer**: **贺洋 (`Yang He`)** — Open to full-time technical roles in Shenzhen (AI Workflow / Cross-Border ERP IT / Software Implementation & QA).
- 🌐 **Portfolio**: https://wang-builds.github.io/portfolio/
- 📧 **Email**: `3152557994@qq.com`
