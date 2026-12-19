[English](README.md) | [简体中文](README.zh-CN.md) | [العربية](README.ar.md)

<div dir="rtl">

# مرحباً، أنا Raymond Hu 👋

**مهندس أتمتة البيانات بلغة Python** — أحوّل ملفات PDF غير المنظمة ومواقع الويب العامة وواجهات API وملفات CSV/Excel التالفة إلى جداول بيانات نظيفة ومنسقة وأنظمة أتمتة مختبرة.

</div>

[![Live Interactive Portfolio](https://img.shields.io/badge/Live_Interactive_Demos-mrhusiling.github.io-059669?style=for-the-badge)](https://mrhusiling.github.io)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://github.com/mrhusiling)
[![Free 20-Row Sample](https://img.shields.io/badge/Free_20--Row_Sample-Before_You_Pay-38BDF8?style=for-the-badge)](https://mrhusiling.github.io#estimator)

<div dir="rtl">

> **أسلوب العمل:** تواصل كتابي مرن مع شروحات مرئية قصيرة دون الحاجة إلى مكالمات فيديو عبر المناطق الزمنية. أرسل عينة ملف أو رابطاً عاماً للحصول على **معاينة مجانية من 20 صفاً** قبل الطلب.

---

## منصات العرض التفاعلية المباشرة

جرّب مسارات المعالجة الثلاثة مباشرة من المتصفح دون تثبيت أي برامج:

- **[معرض الأعمال التفاعلي](https://mrhusiling.github.io)**
  - **استوديو استخراج PDF** — معاينة بصرية لمربعات الاستخراج، مطابقة النصوص، وتجربة لصق النصوص أو رفع `.txt`
  - **وحدة استخراج الويب العام** — اختيار الحقول ديناميكياً، معاينة DOM، وتصدير كود Playwright
  - **مختبر تنظيف Excel / CSV** — رفع ملف `.csv` محلي وتجربة قواعد Pandas وتوليد الكود تلقائياً

---

## فهرس الخدمات والمستودعات البرمجية

> يحتوي كل مستودع على **صورة GIF حية للتنفيذ**، و**لقطة شاشة Before → After مخفية الهوية**، ومخطط Mermaid، وأهم مقتطفات الكود، وتوثيق ثلاثي اللغات.

</div>

| مجال الخدمة | المستودع البرمجي | أبرز القدرات | حالة الاختبارات |
| :--- | :--- | :--- | :--- |
| **استخراج PDF إلى Excel** | [`pdf-to-excel-extractor`](https://github.com/mrhusiling/pdf-to-excel-extractor) | `pdfplumber`، توحيد التواريخ والعملات، `.xlsx` منسق، تنبيهات النقص | [![CI](https://github.com/mrhusiling/pdf-to-excel-extractor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/pdf-to-excel-extractor/actions/workflows/ci.yml) |
| **استخراج بيانات الويب العام** | [`public-web-scraper-starter`](https://github.com/mrhusiling/public-web-scraper-starter) | `BeautifulSoup` / `Playwright`، إزالة تكرار النطاقات، `.xlsx` و `.json` | [![CI](https://github.com/mrhusiling/public-web-scraper-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/public-web-scraper-starter/actions/workflows/ci.yml) |
| **دمج وتنظيف CSV و Excel** | [`excel-csv-merge-cleaner`](https://github.com/mrhusiling/excel-csv-merge-cleaner) | دمج الملفات، ترميز `utf-8-sig`، تواريخ ISO، ورقة `Audit Summary` | [![CI](https://github.com/mrhusiling/excel-csv-merge-cleaner/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/excel-csv-merge-cleaner/actions/workflows/ci.yml) |
| **مراقبة أسعار ومخزون المتاجر** | [`ecommerce-price-stock-monitor`](https://github.com/mrhusiling/ecommerce-price-stock-monitor) | مقارنة اللقطات، تنبيهات تغيّر السعر والنفاد، `.xlsx` + Webhook JSON | [![CI](https://github.com/mrhusiling/ecommerce-price-stock-monitor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/ecommerce-price-stock-monitor/actions/workflows/ci.yml) |
| **مطابقة كشوف البنك والفواتير** | [`bank-invoice-reconciler`](https://github.com/mrhusiling/bank-invoice-reconciler) | ملف `.xlsx` من 3 أوراق (`Matched` / `Mismatch` / `Unmatched`) + نافذة `±3 أيام` | [![CI](https://github.com/mrhusiling/bank-invoice-reconciler/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/bank-invoice-reconciler/actions/workflows/ci.yml) |
| **مزامنة API إلى SQLite و Excel** | [`api-to-sheets-etl-starter`](https://github.com/mrhusiling/api-to-sheets-etl-starter) | سحب JSON متعدد الصفحات، تحديث SQLite دون تكرار، تصدير `.xlsx` | [![CI](https://github.com/mrhusiling/api-to-sheets-etl-starter/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/api-to-sheets-etl-starter/actions/workflows/ci.yml) |
| **موقع العرض التفاعلي** | [`mrhusiling.github.io`](https://github.com/mrhusiling/mrhusiling.github.io) | موقع ثابت HTML/CSS/JS مع 3 منصات تفاعلية وحاسبة ROI | متاح على [mrhusiling.github.io](https://mrhusiling.github.io) |

<div dir="rtl">

---

## معايير الجودة والخصوصية

- **وسم الأخطاء بدلاً من تجاهلها:** أي رقم ضريبي ناقص أو فرق مالي يتم تمييزه بوضوح.
- **سرية تامة وفق NDA:** جميع أسماء الشركات والأفراد والبريد الإلكتروني في العينات مخفية بالرمز `**`.
- **توافق كامل مع Excel:** ترميز `utf-8-sig` (BOM) وتنسيق رقمي للعملات وتجميد العناوين.
- **بيانات عامة ومصرح بها فقط:** استخراج الصفحات العامة دون تجاوز تسجيل الدخول أو CAPTCHA.

</div>
