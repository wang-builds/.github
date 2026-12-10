<div align="center">

# Wang Builds · Yang He (贺洋)

**Practical AI Workflow Automation, ERP SQL Reconciliation & Zero-Bloat Native Utilities**  
**专注可落地的 AI 自动化工作流、企业 ERP 数据对账工具与轻量原生效率软件**

[![Portfolio](https://img.shields.io/badge/Live_Portfolio-在线工程作品集-10b981?style=for-the-badge)](https://wang-builds.github.io/portfolio/)
[![DocAudit Sandbox](https://img.shields.io/badge/Serverdex_%231-DocAudit_Agent-6366f1?style=for-the-badge)](https://wang-builds.github.io/docaudit-agent/)
[![CrossFlow Sandbox](https://img.shields.io/badge/Live_Demo-CrossFlow_ERP-2563eb?style=for-the-badge)](https://wang-builds.github.io/crossflow-agent/)
[![CutWord DMG](https://img.shields.io/badge/macOS_2.2MB-CutWord_剪字-0f172a?style=for-the-badge&logo=apple)](https://github.com/wang-builds/cutword/releases/latest)

</div>

---

## 🚀 Flagship Open-Source & Production Projects / 核心开源与上线作品

### 1. [DocAudit-Agent](https://github.com/wang-builds/docaudit-agent) — Hybrid Contract & Tender Document Auditor ([👉 Live Sandbox / 在线试玩](https://wang-builds.github.io/docaudit-agent/))
- **EN**: Deterministic `.docx` OOXML parser + 6 financial/table/header/date rules (`100%` recall on 48-doc test suite, `39/39 pytest`) paired with context-pruned LLM clause review (`-45%` tokens) and MCP server support (**#1 / 2,442** on [Serverdex Legal/Gov](https://serverdex.io/server/io-github-a3152557994-ship-it-bid-docx-checker) & **86/100** on [mcptry](https://mcptry.com/servers/io.github.a3152557994-ship-it/bid-docx-checker)).
- **中文**：面向招投标书与商务合同，先用 Python 拆解 Word 底层 XML 100% 拦下金额大小写不符、表格加总算错、页眉串档等 6 类硬错，再交 AI 复核风险条款，节省约 45% 模型调用成本。

### 2. [CrossFlow-Agent](https://github.com/wang-builds/crossflow-agent) — Cross-Border ERP SQL Reconciler & Alert Flow ([👉 Live Dashboard / 在线看板](https://wang-builds.github.io/crossflow-agent/))
- **EN**: ANSI-SQL (`LEFT JOIN` / `ROW_NUMBER` / `GROUP BY HAVING`) reconciliation engine detecting 6 high-risk ERP order, SKU mapping, margin, freight overage, refund-dispatched, and oversell anomalies (`12/12 pytest`), paired with local REST API, Dify/n8n workflow templates, and Feishu alert cards.
- **中文**：针对多平台订单、SKU 成本表与物流运费账单，秒级拦截重复导单、SKU 漏映射、毛利倒挂、抛重运费虚高、退款仍出库与超卖 6 类异常（12/12 单测全绿），附零上传在线看板与 Dify/n8n 告警模板。

### 3. [CutWord · 剪字](https://github.com/wang-builds/cutword) — 2.2 MB Native macOS Talk-Video Editor & CLI ([👉 Latest DMG](https://github.com/wang-builds/cutword/releases/latest))
- **EN**: Pure Swift 6 native app & headless CLI for 100% offline silence/filler removal (`-41%` redundant length, `60+` DMG downloads), exporting subtitled MP4, `.srt`, and `FCPXML`. Install via `brew install --cask --no-quarantine wang-builds/tap/cutword`.
- **中文**：纯离线原生桌面端与命令行批处理工具（安装包仅 2.2 MB，素材零上传），自动切掉静音气口、口癖与重录废句，一键导出字幕成片与剪映/FCP 工程。

### 4. [Shopify-FAQ-GEO](https://github.com/wang-builds/shopify-faq-geo) & Multi-Platform Shipped Products（实名：`Yang He`）
- **4 Live iOS Apps (174 Regions)**: [**PureScan · 配料照妖镜**](https://apps.apple.com/app/id6837347918) · [**CleanShield · 净盾**](https://apps.apple.com/app/id6836843272) · [**WaitCam · 等片相机**](https://apps.apple.com/app/id6837624010) · [**CupSnap · 贴一杯**](https://apps.apple.com/app/id6837625024)
- **Live Tools & APIs**: [**Shopify Review-to-FAQ & GEO Engine**](https://wang-builds.github.io/shopify-faq-geo/) · [**Store Radar MCP**](https://a3152557994-ship-it.github.io/store-radar-mcp/) · [**GEO Doctor**](https://a3152557994-ship-it.github.io/geo-doctor/) · [**Apify Store (`radarlabs_dev` · 4 Actors)**](https://apify.com/radarlabs_dev)

---

## 📬 Contact & Collaboration / 合作与工作联系

- 👤 **Author & Maintainer**: **贺洋 (`Yang He`)** — Immediate availability (Remote / On-site / Custom Delivery · 离职随时到岗，支持远程、任意城市到岗或项目定制).
- 🌐 **Interactive Portfolio**: https://wang-builds.github.io/portfolio/
- 📧 **Email**: `3152557994@qq.com` / `a3152557994@gmail.com`
