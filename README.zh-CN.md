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
| **在线交互作品集网站** | [`mrhusiling.github.io`](https://github.com/mrhusiling/mrhusiling.github.io) | 纯静态 HTML/CSS/JS、3 个不同风格交互台 + ROI 工时计算器 | 已上线 [mrhusiling.github.io](https://mrhusiling.github.io) |

---

## 核心工程交付标准

- **异常留痕不静默丢弃**：缺失税号、无法解析的日期或金额差额都会明确标出，不悄悄丢数。
- **NDA 级隐私脱敏**：所有公开样例公司名、人名、邮箱与账号均用 `**` 遮罩，真实客户数据绝不外泄。
- **Excel 成品级编码与排版**：CSV 默认 `utf-8-sig`（BOM），`.xlsx` 带表头冻结与规范货币数字格式。
- **仅采集公开合规数据**：严格面向免登录公开网页与礼貌限流，绝不破解登录墙或验证码。
