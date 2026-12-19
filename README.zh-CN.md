[English](README.md) | [简体中文](README.zh-CN.md) | [العربية](README.ar.md)

# 你好，我是 Raymond Hu 👋

**Python 数据自动化工程师** —— 专注把杂乱的 PDF、公开网页、API 接口和破损的 CSV/Excel 表格，转化为结构清晰、样式规范的成品 Excel 与经过测试的 Python 自动化管线。

[![在线交互作品集](https://img.shields.io/badge/在线交互演示-mrhusiling.github.io-059669?style=for-the-badge)](https://mrhusiling.github.io)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/mrhusiling)
[![免费 20 行试做](https://img.shields.io/badge/免费试做-下单前先看20行样例-38BDF8?style=for-the-badge)](https://mrhusiling.github.io#estimator)

> **协作方式**：全书面异步沟通 + 短视频/截屏讲解（跨欧美/亚太时区无需开语音会）。下单前先发 1~2 份样例文件或公开网址，免费为你跑通 **20 行实测预览**。

---

## 在线可交互演示台（无需安装）

直接打开浏览器即可在线试玩 3 大核心管线：

- **[Raymond Hu 在线交互作品集](https://mrhusiling.github.io)**
  - **PDF 提取工作台**：文档框选视图、正则/锚点提取、支持自定义文本与本地 `.txt` 上传
  - **公开网页采集控制台**：字段自由勾选、模拟 DOM 节点高亮、Playwright 脚本导出
  - **Excel / CSV 清洗实验室**：支持上传本地 `.csv` 实时清洗、查看前后 Diff 与自动生成的 Pandas 代码

---

## 服务与开源样板仓库索引

> 每个仓库内部均配有 **执行过程动图（GIF）**、**脱敏对比截图（PNG）**、Mermaid 流程图、核心代码片段与 **英 / 中 / 阿三语文档**。

| 业务方向 | 样板仓库 | 核心能力 | 自动化测试状态 |
| :--- | :--- | :--- | :--- |
| **PDF 发票/账单转 Excel** | [`pdf-to-excel-extractor`](https://github.com/mrhusiling/pdf-to-excel-extractor) | `pdfplumber`、ISO 日期与货币解析、成品 `.xlsx`、缺失字段标黄 | [![CI](https://github.com/mrhusiling/pdf-to-excel-extractor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/pdf-to-excel-extractor/actions/workflows/ci.yml) |
| **公开网页目录采集** | [`public-web-scraper-starter`](https://github.com/mrhusiling/public-web-scraper-starter) | `BeautifulSoup` / `Playwright`、域名去重、成品 `.xlsx` 与 `.json` | [![CI](https://github.com/mrhusiling/public-web-scraper-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/public-web-scraper-starter/actions/workflows/ci.yml) |
| **多表 CSV/Excel 合并清洗** | [`excel-csv-merge-cleaner`](https://github.com/mrhusiling/excel-csv-merge-cleaner) | 多表合并、`utf-8-sig` 防乱码、ISO 日期与 `Audit Summary` 页签 | [![CI](https://github.com/mrhusiling/excel-csv-merge-cleaner/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/excel-csv-merge-cleaner/actions/workflows/ci.yml) |
| **电商价格与库存监控** | [`ecommerce-price-stock-monitor`](https://github.com/mrhusiling/ecommerce-price-stock-monitor) | 快照差异对比、降价/缺货提醒、双表 `.xlsx` + Webhook JSON | [![CI](https://github.com/mrhusiling/ecommerce-price-stock-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/ecommerce-price-stock-monitor/actions/workflows/ci.yml) |
| **银行流水与发票对账** | [`bank-invoice-reconciler`](https://github.com/mrhusiling/bank-invoice-reconciler) | 3 页签 `.xlsx`（匹配 / 金额差异 / 未匹配）+ `±3天` 容差匹配 | [![CI](https://github.com/mrhusiling/bank-invoice-reconciler/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/bank-invoice-reconciler/actions/workflows/ci.yml) |
| **分页 API → SQLite/Excel ETL** | [`api-to-sheets-etl-starter`](https://github.com/mrhusiling/api-to-sheets-etl-starter) | 分页 JSON 拉取、SQLite 幂等 Upsert 去重、成品 `.xlsx` 同步 | [![CI](https://github.com/mrhusiling/api-to-sheets-etl-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/api-to-sheets-etl-starter/actions/workflows/ci.yml) |
| **文档配图光照漂白实验室** | [`document-diagram-whitener-lab`](https://github.com/mrhusiling/document-diagram-whitener-lab) | OpenCV 光照除法去阴影、纯白 `#FFFFFF` 打印图、`box_2d` 裁剪与交互台 | [![CI](https://github.com/mrhusiling/document-diagram-whitener-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/document-diagram-whitener-lab/actions/workflows/ci.yml) |
| **取景框逆矩阵裁剪 + Vision LLM** | [`viewfinder-crop-llm-extractor`](https://github.com/mrhusiling/viewfinder-crop-llm-extractor) | `FILL_CENTER` 逆投影裁剪、EXIF 摆正压缩、严格 JSON 提取与 `.xlsx` | [![CI](https://github.com/mrhusiling/viewfinder-crop-llm-extractor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/viewfinder-crop-llm-extractor/actions/workflows/ci.yml) |
| **LaTeX / KaTeX 令牌隔离渲染** | [`latex-katex-stem-renderer`](https://github.com/mrhusiling/latex-katex-stem-renderer) | 数学字符豆腐块修复、4 阶段 Token 隔离、实时 KaTeX 预览与 Unicode 导出 | [![CI](https://github.com/mrhusiling/latex-katex-stem-renderer/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/latex-katex-stem-renderer/actions/workflows/ci.yml) |
| **文档结构化 OCR 接入 API** | [`document-ocr-intake-api`](https://github.com/mrhusiling/document-ocr-intake-api) | FastAPI Bearer/CIDR 鉴权、Mod 11-2 校验、4 字段去重与 `.xlsx` 台账 | [![CI](https://github.com/mrhusiling/document-ocr-intake-api/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/document-ocr-intake-api/actions/workflows/ci.yml) |
| **Chrome MV3 侧边栏采集插件** | [`chrome-mv3-sidepanel-scraper`](https://github.com/mrhusiling/chrome-mv3-sidepanel-scraper) | MV3 侧边栏 DOM 采集、WebCrypto AES-GCM 保险箱与 `.xlsx` 导出 | [![CI](https://github.com/mrhusiling/chrome-mv3-sidepanel-scraper/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/chrome-mv3-sidepanel-scraper/actions/workflows/ci.yml) |
| **网页增量采集与退避同步管线** | [`web-crawl-to-api-pipeline`](https://github.com/mrhusiling/web-crawl-to-api-pipeline) | 纯标准库 `HTMLParser`、SHA-256 增量判重、`429/5xx` 退避重试与台账 | [![CI](https://github.com/mrhusiling/web-crawl-to-api-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/web-crawl-to-api-pipeline/actions/workflows/ci.yml) |
| **FFmpeg + TTS 视频自动合成** | [`ffmpeg-tts-video-assembler`](https://github.com/mrhusiling/ffmpeg-tts-video-assembler) | 自动 `.srt` 时间轴、Ken Burns 运镜、3 轨混音快启 MP4 与 QC 抽帧 | [![CI](https://github.com/mrhusiling/ffmpeg-tts-video-assembler/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/ffmpeg-tts-video-assembler/actions/workflows/ci.yml) |
| **高可靠 CDP 浏览器守护循环** | [`resilient-browser-daemon`](https://github.com/mrhusiling/resilient-browser-daemon) | `/json/version` 探活、跨平台并发锁、`.daemon.stop` 退出与执行台账 | [![CI](https://github.com/mrhusiling/resilient-browser-daemon/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/resilient-browser-daemon/actions/workflows/ci.yml) |
| **在线交互作品集网站** | [`mrhusiling.github.io`](https://github.com/mrhusiling/mrhusiling.github.io) | 纯静态 HTML/CSS/JS、3 个不同风格交互台 + ROI 工时计算器 | 已上线 [mrhusiling.github.io](https://mrhusiling.github.io) |

---

## 核心工程交付标准

- **异常留痕不静默丢弃**：缺失税号、无法解析的日期或金额差额都会明确标出，不悄悄丢数。
- **NDA 级隐私脱敏**：所有公开样例公司名、人名、邮箱与账号均用 `**` 遮罩，真实客户数据绝不外泄。
- **Excel 成品级编码与排版**：CSV 默认 `utf-8-sig`（BOM），`.xlsx` 带表头冻结与规范货币数字格式。
- **仅采集公开合规数据**：严格面向免登录公开网页与礼貌限流，绝不破解登录墙或验证码。
