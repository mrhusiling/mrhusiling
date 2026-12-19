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
| **تبييض المخططات عبر OpenCV** | [`document-diagram-whitener-lab`](https://github.com/mrhusiling/document-diagram-whitener-lab) | إزالة الظلال وقص `box_2d` مع خلفية `#FFFFFF` نقية ومختبر ويب | [![CI](https://github.com/mrhusiling/document-diagram-whitener-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/document-diagram-whitener-lab/actions/workflows/ci.yml) |
| **قص عدسة التصوير واستخراج LLM** | [`viewfinder-crop-llm-extractor`](https://github.com/mrhusiling/viewfinder-crop-llm-extractor) | مصفوفة `FILL_CENTER` العكسية، ضغط EXIF، واستخراج JSON إلى `.xlsx` | [![CI](https://github.com/mrhusiling/viewfinder-crop-llm-extractor/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/viewfinder-crop-llm-extractor/actions/workflows/ci.yml) |
| **تطبيع LaTeX و KaTeX و mhchem** | [`latex-katex-stem-renderer`](https://github.com/mrhusiling/latex-katex-stem-renderer) | إصلاح رموز الرياضيات، عزل المعادلات على 4 مراحل، ومعاينة KaTeX و Excel | [![CI](https://github.com/mrhusiling/latex-katex-stem-renderer/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/latex-katex-stem-renderer/actions/workflows/ci.yml) |
| **خادم FastAPI لاستقبال OCR** | [`document-ocr-intake-api`](https://github.com/mrhusiling/document-ocr-intake-api) | حماية Bearer و CIDR، فحص Mod 11-2، منع التكرار وتصدير `.xlsx` | [![CI](https://github.com/mrhusiling/document-ocr-intake-api/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/document-ocr-intake-api/actions/workflows/ci.yml) |
| **إضافة Chrome MV3 باللوحة الجانبية** | [`chrome-mv3-sidepanel-scraper`](https://github.com/mrhusiling/chrome-mv3-sidepanel-scraper) | استخراج جداول DOM، تشفير AES-GCM، ومحوّل Excel المرافق | [![CI](https://github.com/mrhusiling/chrome-mv3-sidepanel-scraper/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/chrome-mv3-sidepanel-scraper/actions/workflows/ci.yml) |
| **زحف الويب وكشف التغييرات للـ API** | [`web-crawl-to-api-pipeline`](https://github.com/mrhusiling/web-crawl-to-api-pipeline) | تحليل HTML قياسي، كشف تغيرات SHA-256، إعادة المحاولة وتقرير `.xlsx` | [![CI](https://github.com/mrhusiling/web-crawl-to-api-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/web-crawl-to-api-pipeline/actions/workflows/ci.yml) |
| **مجمع الفيديو عبر FFmpeg و TTS** | [`ffmpeg-tts-video-assembler`](https://github.com/mrhusiling/ffmpeg-tts-video-assembler) | خط زمني `.srt`، حركة Ken Burns، مزج 3 طبقات صوتية وفحص QC | [![CI](https://github.com/mrhusiling/ffmpeg-tts-video-assembler/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/ffmpeg-tts-video-assembler/actions/workflows/ci.yml) |
| **مراقب متصفح CDP مقاوم للأعطال** | [`resilient-browser-daemon`](https://github.com/mrhusiling/resilient-browser-daemon) | فحص `/json/version`، قفل عمليات متزامن، وإيقاف ناعم عبر `.daemon.stop` | [![CI](https://github.com/mrhusiling/resilient-browser-daemon/actions/workflows/ci.yml/badge.svg)](https://github.com/mrhusiling/resilient-browser-daemon/actions/workflows/ci.yml) |
| **موقع العرض التفاعلي** | [`mrhusiling.github.io`](https://github.com/mrhusiling/mrhusiling.github.io) | موقع ثابت HTML/CSS/JS مع 3 منصات تفاعلية وحاسبة ROI | متاح على [mrhusiling.github.io](https://mrhusiling.github.io) |

<div dir="rtl">

---

## معايير الجودة والخصوصية

- **وسم الأخطاء بدلاً من تجاهلها:** أي رقم ضريبي ناقص أو فرق مالي يتم تمييزه بوضوح.
- **سرية تامة وفق NDA:** جميع أسماء الشركات والأفراد والبريد الإلكتروني في العينات مخفية بالرمز `**`.
- **توافق كامل مع Excel:** ترميز `utf-8-sig` (BOM) وتنسيق رقمي للعملات وتجميد العناوين.
- **بيانات عامة ومصرح بها فقط:** استخراج الصفحات العامة دون تجاوز تسجيل الدخول أو CAPTCHA.

</div>
