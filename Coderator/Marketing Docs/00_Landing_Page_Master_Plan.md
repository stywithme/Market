# Coderator Landing Page — Master Plan
### الخطة المرجعية الشاملة لبناء الموقع التسويقي لشركة كوديراتور

**Brand Name:** Coderator  
**Company (EN):** Coderator for AI & Programming  
**Company (AR):** شركة كوديراتور للذكاء الاصطناعى والبرمجة  
**Document Version:** 1.0  
**Date:** 2026-03-14

---

## جدول المحتويات

- [1. ملخص المشروع والأهداف الاستراتيجية](#1-ملخص-المشروع-والأهداف-الاستراتيجية)
- [2. مرحلة الاستكشاف والبحث (Discovery & Research)](#2-مرحلة-الاستكشاف-والبحث)
- [3. الاستراتيجية والتخطيط (Strategy & Planning)](#3-الاستراتيجية-والتخطيط)
- [4. هندسة المعلومات (Information Architecture)](#4-هندسة-المعلومات)
- [5. المحتوى والنصوص (Content Creation)](#5-المحتوى-والنصوص)
- [6. تصميم تجربة المستخدم والواجهات (UX/UI Design)](#6-تصميم-تجربة-المستخدم-والواجهات)
- [7. الهندسة التقنية (Technical Architecture)](#7-الهندسة-التقنية)
- [8. التطوير البرمجى (Development)](#8-التطوير-البرمجى)
- [9. تنفيذ SEO / GEO / AEO](#9-تنفيذ-seo--geo--aeo)
- [10. التحليلات والقياس (Analytics & Tracking)](#10-التحليلات-والقياس)
- [11. الاختبار وضمان الجودة (Testing & QA)](#11-الاختبار-وضمان-الجودة)
- [12. الإطلاق وما بعد الإطلاق (Launch & Post-Launch)](#12-الإطلاق-وما-بعد-الإطلاق)
- [ملحق: مصفوفة المخرجات لكل مرحلة](#ملحق-مصفوفة-المخرجات-لكل-مرحلة)

---

## 1. ملخص المشروع والأهداف الاستراتيجية

### 1.1 وصف المشروع

بناء موقع تسويقى (Landing Hub) احترافى لشركة Coderator يعمل كـ:
- **آلة توليد عملاء محتملين** (Lead Generation Engine) لقطاع B2B
- **منصة إبهار تقنى** تُقنع صناع القرار بقدرات الشركة
- **كيان رقمى ذكى** متوافق مع محركات البحث التقليدية والتوليدية ومحركات الإجابة

### 1.2 الأهداف القابلة للقياس

| الهدف | المؤشر (KPI) | المستهدف خلال 6 أشهر |
|-------|-------------|----------------------|
| زيارات عضوية من محركات البحث | Organic Sessions | بناء قاعدة أولية + تصدر 10 كلمات مفتاحية |
| تحويل الزوار لعملاء محتملين | Conversion Rate | ≥ 3% للزيارات العضوية، ≥ 5% للإعلانات |
| استقبال زيارات إعلانية بكفاءة | Cost per Lead (CPL) | تحسين مستمر بعد إطلاق الحملات |
| الظهور فى AI Overviews | AI Citation Rate | ظهور فى استعلامات B2B تقنية مستهدفة |
| أداء الصفحة | Core Web Vitals | LCP < 2.5s, CLS < 0.1, INP < 200ms |
| تجربة ثنائية اللغة | Bounce Rate (AR vs EN) | < 40% لكل لغة |

### 1.3 السوق المستهدف

- **الجغرافيا:** مصر — دول الخليج العربى (السعودية، الإمارات، قطر، الكويت، البحرين، عُمان)
- **القطاع:** B2B — شركات ومؤسسات تبحث عن حلول برمجية ودمج ذكاء اصطناعى
- **صناع القرار:** CTOs, CIOs, CEOs, VP Engineering, IT Directors, Digital Transformation Officers

### 1.4 القيود التقنية القائمة

- Frontend: **React 19 + Vite + TypeScript + Tailwind CSS 4**
- الموقع الحالى هو تطبيق محاسبى مُصادق (Authenticated) — لا يوجد صفحة تسويقية حالياً
- الباك اند: Nest.js — لكن الـ Landing Page ستكون **Front-end driven** بشكل أساسى

---

## 2. مرحلة الاستكشاف والبحث

> **الهدف:** بناء قاعدة معرفية صلبة قبل أى تصميم أو كود

### 2.1 بحث شخصية المشترى (Buyer Persona Research)

**المطلوب تنفيذه:**
- [ ] تحديد 3-4 شخصيات مشترى أساسية (Buyer Personas) بالتفصيل
- [ ] لكل شخصية: المسمى الوظيفى، حجم الشركة، التحديات اليومية، معايير اتخاذ القرار، مصادر المعلومات
- [ ] تحليل رحلة المشترى B2B (Awareness → Consideration → Decision) وتحديد نقاط التماس مع الموقع

**نموذج المخرج:** `Docs/Landing/01_Buyer_Personas.md`

### 2.2 تحليل المنافسين (Competitor Analysis)

**المطلوب تنفيذه:**
- [ ] تحديد 8-10 منافسين مباشرين وغير مباشرين فى المنطقة (Software Houses + AI Companies)
- [ ] تحليل مواقعهم التسويقية: الهيكل، الرسائل، عناصر الإقناع، CTAs، السرعة، التجربة على الموبايل
- [ ] تحليل SEO للمنافسين: الكلمات المفتاحية التى يتصدرون بها، Domain Authority، Backlink Profile
- [ ] تحليل وجودهم فى AI Overviews و ChatGPT responses
- [ ] استخراج الفجوات والفرص التى يمكن استغلالها

**نموذج المخرج:** `Docs/Landing/02_Competitor_Analysis.md`

### 2.3 بحث الكلمات المفتاحية (Keyword Research)

**المطلوب تنفيذه:**
- [ ] بحث كلمات مفتاحية عربية وإنجليزية منفصل
- [ ] التركيز على High-Intent Keywords (نية شراء/تعاقد واضحة)
- [ ] تصنيف الكلمات حسب: Informational / Commercial / Transactional
- [ ] تحليل Search Volume و Keyword Difficulty لكل كلمة
- [ ] تحديد Long-tail Keywords خاصة بكل خدمة وكل سوق جغرافى
- [ ] بحث الأسئلة الشائعة (People Also Ask) المرتبطة بخدمات الشركة

**أمثلة على محاور البحث:**
```
AR: "أفضل شركة تطوير برمجيات مخصصة فى السعودية"
AR: "حلول الذكاء الاصطناعى التوليدى للشركات فى الخليج"
AR: "شركة برمجة أنظمة متقدمة فى مصر"
EN: "custom software development company MENA"
EN: "generative AI integration services Gulf region"
EN: "enterprise AI solutions Saudi Arabia"
```

**نموذج المخرج:** `Docs/Landing/03_Keyword_Research.md`

### 2.4 تحليل المحتوى والأصول المتاحة (Content Audit)

**المطلوب تنفيذه:**
- [ ] جرد سابقة الأعمال الفعلية للشركة (المشاريع المنفذة)
- [ ] تحديد 3-5 مشاريع يمكن تحويلها لدراسات حالة (Case Studies)
- [ ] جرد الأصول البصرية المتاحة (شعارات عملاء، صور فريق، لقطات شاشة لأنظمة)
- [ ] تحديد الفجوات: ما المحتوى الذى يجب إنشاؤه من الصفر؟

**نموذج المخرج:** `Docs/Landing/04_Content_Audit.md`

---

## 3. الاستراتيجية والتخطيط

> **الهدف:** تحويل نتائج البحث إلى قرارات استراتيجية واضحة

### 3.1 استراتيجية الرسائل والتموضع (Messaging & Positioning)

**المطلوب تنفيذه:**
- [ ] صياغة عرض القيمة الفريد (UVP) — جملة واحدة واضحة بالعربية والإنجليزية
- [ ] صياغة الرسائل الرئيسية لكل شخصية مشترى
- [ ] تحديد نبرة الصوت (Tone of Voice) للعلامة التجارية
- [ ] صياغة Tagline للشركة (AR + EN)
- [ ] تطبيق صيغة: **Outcome → System → AI Capability → Region Fit → Proof → CTA**

**نموذج المخرج:** `Docs/Landing/05_Messaging_Strategy.md`

### 3.2 استراتيجية المحتوى ثنائى اللغة (Bilingual Content Strategy)

**المطلوب تنفيذه:**
- [ ] تحديد المحتوى المطلوب لكل لغة (AR / EN) — ليس ترجمة حرفية بل محتوى مُكيّف ثقافياً
- [ ] تحديد اللغة الافتراضية حسب الـ Geo-IP أو تفضيل المستخدم
- [ ] تحديد استراتيجية الـ URL: مسارات منفصلة (`/ar/`, `/en/`) مع hreflang annotations
- [ ] تحديد المحتوى المشترك vs المحتوى الخاص بكل سوق

**نموذج المخرج:** `Docs/Landing/06_Bilingual_Strategy.md`

### 3.3 استراتيجية SEO / GEO / AEO الموحدة

**المطلوب تنفيذه:**
- [ ] وضع خطة SEO On-page: العناوين، Meta Tags، Internal Linking، URL Structure
- [ ] وضع خطة SEO Off-page: Backlink Strategy، Brand Citations، Guest Posts
- [ ] وضع خطة GEO: بناء الكثافة السياقية (Contextual Density)، تعزيز Share of Voice، استراتيجية Thought Leadership
- [ ] وضع خطة AEO: هيكلة FAQ، صياغة Quotable Blocks، تحسين Featured Snippets
- [ ] تخطيط Schema Markup: Organization, FAQPage, SoftwareApplication, LocalBusiness, Speakable
- [ ] تحديد الصفحات الداعمة (Supporting Pages) المطلوبة لاستراتيجية AI Fan-out

**نموذج المخرج:** `Docs/Landing/07_SEO_GEO_AEO_Strategy.md`

### 3.4 استراتيجية التحويل (Conversion Strategy)

**المطلوب تنفيذه:**
- [ ] تصميم سلم القيمة (Value Ladder): من أول تفاعل → حتى التعاقد
- [ ] تحديد CTA الأساسى والثانوى لكل قسم من الصفحة
- [ ] تصميم نماذج الاتصال متعددة الخطوات (Multi-step Forms)
- [ ] تحديد Lead Magnets: AI Readiness Assessment, Automation Opportunity Map, ROI Calculator
- [ ] تخطيط مسارات الزوار حسب المصدر (عضوى / إعلانات LinkedIn / إعلانات Meta)

**سلم القيمة المقترح:**
```
المستوى 1 (Zero Risk): تحميل تقرير / أداة مجانية
المستوى 2 (Low Risk): حجز جلسة استشارية مجانية (15-30 دقيقة)
المستوى 3 (Medium Risk): طلب عرض توضيحى (Demo) مخصص
المستوى 4 (Commitment): طلب عرض سعر / بدء مشروع
```

**نموذج المخرج:** `Docs/Landing/08_Conversion_Strategy.md`

### 3.5 استراتيجية استقبال الحملات الإعلانية (Paid Traffic Strategy)

**المطلوب تنفيذه:**
- [ ] تحديد أنواع الحملات المتوقعة: LinkedIn (استهداف مهنى) + Meta (استهداف واسع)
- [ ] تصميم Message Match: ربط كل نوع إعلان بقسم أو صفحة هبوط مخصصة
- [ ] تحديد هل نحتاج صفحات هبوط فرعية (Sub-landing pages) لحملات محددة
- [ ] تخطيط UTM Parameters و Conversion Tracking Events
- [ ] تحديد الحد الأدنى من الأحداث التحويلية (50 event/week لـ Meta)

**نموذج المخرج:** `Docs/Landing/09_Paid_Traffic_Strategy.md`

---

## 4. هندسة المعلومات

> **الهدف:** تحديد هيكل الموقع وتدفق المستخدم بدقة

### 4.1 خريطة الموقع (Sitemap)

**الهيكل المقترح:**

```
coderator.com/
├── /en/                          ← English Landing Hub
│   ├── /en/services/
│   │   ├── /en/services/ai-integration
│   │   ├── /en/services/custom-software
│   │   ├── /en/services/enterprise-systems
│   │   └── /en/services/data-ai-consulting
│   ├── /en/case-studies/
│   │   ├── /en/case-studies/[slug]
│   ├── /en/industries/
│   │   ├── /en/industries/healthcare
│   │   ├── /en/industries/retail-logistics
│   │   ├── /en/industries/finance
│   │   └── /en/industries/government
│   ├── /en/about/
│   ├── /en/blog/                 ← مرحلة لاحقة
│   ├── /en/contact/
│   └── /en/resources/            ← Lead Magnets downloads
│
├── /ar/                          ← Arabic Landing Hub (RTL)
│   └── (نفس الهيكل بالعربية)
│
├── /app/                         ← التطبيق المحاسبى (القائم حالياً)
│   ├── /app/login
│   ├── /app/dashboard
│   └── ...
│
├── sitemap.xml
└── robots.txt
```

**المطلوب تنفيذه:**
- [ ] تحديد الهيكل النهائى للصفحات مع مراعاة قابلية التوسع
- [ ] تحديد العلاقة بين الموقع التسويقى والتطبيق المحاسبى (مسارات منفصلة `/app/`)
- [ ] تصميم نظام Internal Linking بين الصفحات

**نموذج المخرج:** `Docs/Landing/10_Sitemap.md`

### 4.2 هيكل أقسام الصفحة الرئيسية (Landing Hub Sections)

**الترتيب المقترح بناءً على الأبحاث:**

| # | القسم | الهدف | ملاحظات SEO/GEO/AEO |
|---|-------|-------|---------------------|
| 1 | **Hero Section** | إبهار أولى + UVP + CTA | H1 يحتوى كلمة مفتاحية رئيسية |
| 2 | **Trust Strip** | بناء ثقة فورية | شعارات عملاء + مقاييس (مشاريع، سنوات خبرة) |
| 3 | **Services (Outcome-Led)** | عرض الخدمات كنتائج أعمال | كل خدمة تربط بصفحة تفصيلية (fan-out) |
| 4 | **AI Playground / Interactive Demo** | إبهار تفاعلى — "أرنى لا تخبرنى" | يزيد Dwell Time بشكل كبير |
| 5 | **Case Studies** | إثبات القدرة بالأرقام | مشكلة → حل → نتيجة مالية |
| 6 | **How We Deliver** | شفافية العملية (5-7 خطوات) | يقلل إدراك المخاطر |
| 7 | **Industries Matrix** | إظهار التخصص القطاعى | كل قطاع يربط بصفحة تفصيلية |
| 8 | **Testimonials & Social Proof** | أدلة اجتماعية من عملاء حقيقيين | شهادات بالاسم والمسمى الوظيفى |
| 9 | **Lead Magnet / Offer** | تحويل الزوار المهتمين | عرض منخفض المخاطر (تقييم مجانى) |
| 10 | **FAQ** | إجابات مباشرة + AEO | أسئلة حقيقية يسألها العملاء |
| 11 | **Final CTA + Contact** | تحويل نهائى | نموذج بسيط + خيار حجز موعد |
| 12 | **Footer** | معلومات الشركة + روابط | Organization Schema, LocalBusiness |

**نموذج المخرج:** `Docs/Landing/11_Page_Sections_Spec.md`

### 4.3 تدفقات المستخدم (User Flows)

**المطلوب تنفيذه:**
- [ ] تصميم User Flow للزائر العضوى (من محرك البحث)
- [ ] تصميم User Flow للزائر من إعلان LinkedIn
- [ ] تصميم User Flow للزائر من إعلان Meta
- [ ] تصميم User Flow للزائر من AI Overview / ChatGPT
- [ ] تحديد نقاط التحويل (Conversion Points) فى كل تدفق

**نموذج المخرج:** `Docs/Landing/12_User_Flows.md`

---

## 5. المحتوى والنصوص

> **الهدف:** إنتاج كل المحتوى النصى والبصرى المطلوب قبل التطوير

### 5.1 النصوص التسويقية (Copywriting)

**المطلوب تنفيذه لكل لغة (AR + EN):**
- [ ] كتابة Hero Headlines و Sub-headlines (3-5 بدائل للاختبار)
- [ ] كتابة وصف كل خدمة (Outcome-Led — ليس Feature-Led)
- [ ] كتابة نصوص CTAs لكل قسم
- [ ] كتابة نصوص قسم "كيف نعمل" (How We Deliver)
- [ ] كتابة محتوى قسم "من نحن" (About)
- [ ] كتابة نصوص Lead Magnets والعروض

**قواعد الكتابة:**
- النصوص العربية: عربية فصحى حديثة (MSA) مع مصطلحات تقنية متعارف عليها
- النصوص الإنجليزية: Professional, concise, outcome-focused
- كل نص يجب أن يكون Scannable: فقرات قصيرة، نقاط مختصرة، عناوين فرعية
- تطبيق مبدأ Quotable Blocks: كل فقرة رئيسية تبدأ بإجابة مباشرة (30-60 كلمة) ثم التوسع

**نموذج المخرج:** `Docs/Landing/13_Copy_AR.md` + `Docs/Landing/13_Copy_EN.md`

### 5.2 دراسات الحالة (Case Studies)

**المطلوب تنفيذه لكل دراسة حالة:**
- [ ] اختيار 3-5 مشاريع لتحويلها لدراسات حالة
- [ ] لكل مشروع: المشكلة → القيود → النهج → النظام المُسلّم → النتائج القابلة للقياس → الجدول الزمنى
- [ ] التركيز على ROI ومقاييس الأثر المالى/التشغيلى
- [ ] إنشاء نسخة مختصرة (للصفحة الرئيسية) ونسخة تفصيلية (لصفحة مستقلة)
- [ ] الكتابة بالعربية والإنجليزية

**نموذج المخرج:** `Docs/Landing/14_Case_Studies/`

### 5.3 محتوى الأسئلة الشائعة (FAQ Content)

**المطلوب تنفيذه:**
- [ ] جمع الأسئلة الحقيقية التى يسألها العملاء المحتملون
- [ ] تصنيف الأسئلة: عامة / خدمات / تقنية / أسعار / عملية العمل
- [ ] كتابة إجابات بأسلوب AEO: إجابة مباشرة (30-60 كلمة) ثم توسع
- [ ] مطابقة الأسئلة مع People Also Ask من بحث الكلمات المفتاحية

**نموذج المخرج:** `Docs/Landing/15_FAQ_Content.md`

### 5.4 محتوى صفحات الخدمات (Service Pages Content)

**المطلوب تنفيذه لكل خدمة:**
- [ ] عنوان رئيسى يركز على النتيجة (Outcome-Led)
- [ ] وصف تفصيلى للخدمة (300-500 كلمة)
- [ ] حالات الاستخدام (Use Cases) الخاصة بالخدمة
- [ ] ربط بدراسات حالة ذات صلة
- [ ] CTA خاص بالخدمة

**نموذج المخرج:** `Docs/Landing/16_Service_Pages_Content/`

### 5.5 الأصول البصرية (Visual Assets)

**المطلوب إنتاجه:**
- [ ] شعار الشركة بجميع الأحجام والصيغ (SVG, PNG, WebP)
- [ ] أيقونات الخدمات (Icon Set) متسقة مع الهوية البصرية
- [ ] صور أو Illustrations لقسم Hero
- [ ] صور / لقطات شاشة لسابقة الأعمال (مُعدّلة للعرض العام)
- [ ] صور الفريق (إن وُجدت)
- [ ] Open Graph Images لكل صفحة (لمشاركة Social Media)
- [ ] Favicon و Touch Icons

**نموذج المخرج:** `frontend/public/assets/` + `Docs/Landing/17_Visual_Assets_Spec.md`

---

## 6. تصميم تجربة المستخدم والواجهات

> **الهدف:** تصميم تجربة بصرية مبهرة تقنياً وفعالة تحويلياً

### 6.1 نظام التصميم (Design System)

**المطلوب تنفيذه:**
- [ ] تعريف لوحة الألوان الأساسية والثانوية (مع اعتبار التباين للوصولية)
- [ ] اختيار خطوط الويب: خط عربى عالى الوضوح (مثل IBM Plex Arabic, Noto Sans Arabic) + خط إنجليزى احترافى
- [ ] تعريف سلم الأحجام (Type Scale) لكلا اللغتين
- [ ] تصميم مكونات UI الأساسية: Buttons, Cards, Forms, Navigation, Badges
- [ ] تعريف Spacing System (8px grid)
- [ ] تعريف قواعد الحركة والأنيميشن (Motion Guidelines)
- [ ] تعريف أنماط RTL: الاتجاه، المحاذاة، الأيقونات، الرسوم المتحركة

**نموذج المخرج:** `Docs/Landing/18_Design_System.md` + Figma File

### 6.2 التصميم السلكى (Wireframes)

**المطلوب تنفيذه:**
- [ ] Wireframes للصفحة الرئيسية (Desktop + Tablet + Mobile) — نسخة LTR + RTL
- [ ] Wireframes لصفحات الخدمات
- [ ] Wireframes لصفحات دراسات الحالة
- [ ] Wireframes لصفحة من نحن
- [ ] Wireframes لصفحة التواصل
- [ ] Wireframes للنماذج متعددة الخطوات
- [ ] Wireframe لقسم AI Playground

**نموذج المخرج:** Figma Wireframes + `Docs/Landing/19_Wireframes_Summary.md`

### 6.3 التصميم عالى الدقة (High-Fidelity Design)

**المطلوب تنفيذه:**
- [ ] تصميم نهائى لكل الصفحات بناءً على Wireframes المعتمدة
- [ ] تصميم حالات التفاعل: Hover, Active, Focus, Loading, Empty, Error
- [ ] تصميم الأنيميشن والتفاعلات الدقيقة (Micro-interactions)
- [ ] تصميم عناصر الإبهار التفاعلى (Interactive Demo, Before/After Slider)
- [ ] تصميم Dark Mode (اختيارى — يُقيّم حسب الأولوية)
- [ ] مراجعة التصميم على أجهزة حقيقية (خاصة iPhone, Samsung Galaxy)

**نموذج المخرج:** Figma High-Fidelity Designs

### 6.4 تصميم RTL والتوافق الثقافى

**اعتبارات حرجة:**
- [ ] عكس كامل لتدفق الواجهة (Navigation, Icons, Cards, Animations)
- [ ] اختبار الخطوط العربية على جميع الأوزان (Regular, Medium, Bold, ExtraBold)
- [ ] التأكد من عدم اختلاف أطوال النصوص بشكل يكسر التصميم
- [ ] عكس اتجاه الـ Animations (Slide-in من اليمين فى RTL)
- [ ] التأكد من قراءة الأرقام بشكل صحيح (أرقام عربية vs هندية)
- [ ] اختبار Mixed Content (نصوص عربية تحتوى مصطلحات إنجليزية)

### 6.5 تصميم عناصر الإبهار التفاعلى

**العناصر المقترحة (تُقيّم حسب الجدوى والأولوية):**

| العنصر | الوصف | التعقيد | الأثر |
|--------|-------|---------|-------|
| **AI Playground** | واجهة بسيطة يُدخل فيها الزائر تحدى → يرى نتيجة مبهرة | عالى | عالى جداً |
| **Before/After Slider** | منزلق مقارنة بين العملية التقليدية وحل كوديراتور | متوسط | عالى |
| **Animated Stats** | أرقام تتحرك (Count-up) عند الظهور | منخفض | متوسط |
| **Process Timeline** | خطوات العمل تظهر تباعاً مع التمرير | متوسط | متوسط |
| **Interactive Service Cards** | بطاقات تتوسع عند النقر لإظهار تفاصيل | منخفض | متوسط |
| **Particle Background** | خلفية تفاعلية ذكية فى Hero (بدون تأثير على الأداء) | متوسط | متوسط |

**نموذج المخرج:** `Docs/Landing/20_Interactive_Elements_Spec.md`

---

## 7. الهندسة التقنية

> **الهدف:** اتخاذ القرارات التقنية الحاسمة قبل بدء التطوير

### 7.1 قرار SSR / SSG vs CSR

**المشكلة:**
React التقليدى (CSR) يُرسل صفحة HTML فارغة → بوتات البحث و AI لا تستطيع قراءة المحتوى.

**الخيارات المطروحة:**

| الخيار | المزايا | العيوب |
|--------|---------|--------|
| **Next.js (SSR/SSG)** | أفضل SEO, SSR مدمج, Image Optimization, Incremental Static Regeneration | يتطلب Node.js Server, تغيير فى بنية المشروع |
| **Vite + React + SSR Plugin** | البقاء على Vite, مرونة أكبر | إعداد يدوى أكثر, أقل نضجاً |
| **Astro + React Islands** | أداء فائق, SSG افتراضى, يدعم React Components | إطار جديد, منحنى تعلم |
| **Prerendering (react-snap / prerender.io)** | أبسط تطبيق, لا تغيير كبير | محدود مع المحتوى الديناميكى |

**التوصية المبدئية:** تقييم الخيارات فى بحث منفصل واتخاذ قرار مُوثّق.

**نموذج المخرج:** `Docs/Landing/21_SSR_Decision_Record.md`

### 7.2 هيكل المشروع البرمجى

**الهيكل المقترح (يُعدّل بناءً على قرار SSR):**

```
frontend/
├── src/
│   ├── app/                      ← التطبيق المحاسبى (القائم)
│   │   ├── router.tsx
│   │   └── ...
│   │
│   ├── landing/                  ← الموقع التسويقى (الجديد)
│   │   ├── components/
│   │   │   ├── layout/
│   │   │   │   ├── landing-header.tsx
│   │   │   │   ├── landing-footer.tsx
│   │   │   │   └── landing-layout.tsx
│   │   │   ├── sections/
│   │   │   │   ├── hero-section.tsx
│   │   │   │   ├── trust-strip.tsx
│   │   │   │   ├── services-section.tsx
│   │   │   │   ├── ai-playground.tsx
│   │   │   │   ├── case-studies-section.tsx
│   │   │   │   ├── process-section.tsx
│   │   │   │   ├── industries-section.tsx
│   │   │   │   ├── testimonials-section.tsx
│   │   │   │   ├── lead-magnet-section.tsx
│   │   │   │   ├── faq-section.tsx
│   │   │   │   └── contact-section.tsx
│   │   │   ├── interactive/
│   │   │   │   ├── before-after-slider.tsx
│   │   │   │   ├── count-up-stats.tsx
│   │   │   │   └── process-timeline.tsx
│   │   │   └── ui/
│   │   │       ├── section-heading.tsx
│   │   │       ├── service-card.tsx
│   │   │       ├── case-study-card.tsx
│   │   │       ├── testimonial-card.tsx
│   │   │       └── multi-step-form.tsx
│   │   ├── pages/
│   │   │   ├── home-page.tsx
│   │   │   ├── service-page.tsx
│   │   │   ├── case-study-page.tsx
│   │   │   ├── about-page.tsx
│   │   │   ├── contact-page.tsx
│   │   │   └── industry-page.tsx
│   │   ├── content/
│   │   │   ├── ar/               ← المحتوى العربى (JSON/MDX)
│   │   │   └── en/               ← المحتوى الإنجليزى
│   │   ├── hooks/
│   │   │   ├── use-locale.ts
│   │   │   ├── use-scroll-animation.ts
│   │   │   └── use-intersection.ts
│   │   ├── lib/
│   │   │   ├── i18n.ts
│   │   │   ├── seo.ts
│   │   │   └── schema-markup.ts
│   │   └── styles/
│   │       └── landing.css
│   │
│   └── shared/                   ← مكونات مشتركة (إن وُجدت)
```

**نموذج المخرج:** `Docs/Landing/22_Project_Structure.md`

### 7.3 استراتيجية الأداء (Performance Strategy)

**المطلوب تحقيقه:**

| المقياس | الهدف | الاستراتيجية |
|---------|-------|-------------|
| **LCP** | < 2.5s | تحميل Hero أولاً, خطوط مُحمّلة مسبقاً, صور WebP محسنة |
| **CLS** | < 0.1 | أبعاد محددة لكل صورة, Font-display: swap, Reserved space |
| **INP** | < 200ms | تجنب الـ JS الثقيل فى Main Thread, Code Splitting |
| **TTFB** | < 600ms | SSR/SSG, CDN Edge Caching (Cloudflare) |
| **Total Bundle** | < 200KB (initial) | Tree Shaking, Lazy Loading, Dynamic Imports |

**تقنيات الأداء المطلوبة:**
- [ ] صيغ صور الجيل القادم (WebP, AVIF)
- [ ] Lazy Loading لكل المحتوى أسفل الطية (Below the Fold)
- [ ] Preload للموارد الحرجة (خطوط, Hero image)
- [ ] Code Splitting حسب الصفحات والأقسام
- [ ] Service Worker للتخزين المؤقت (PWA-ready)
- [ ] تقليل Third-party Scripts والتحميل المؤجل لها

**نموذج المخرج:** `Docs/Landing/23_Performance_Budget.md`

### 7.4 نظام التدويل (i18n Architecture)

**المطلوب تنفيذه:**
- [ ] اختيار مكتبة i18n: `react-i18next` أو `next-intl` (حسب قرار SSR)
- [ ] تصميم بنية ملفات الترجمة (Namespace-based)
- [ ] تنفيذ Language Switcher
- [ ] تنفيذ RTL/LTR Toggle التلقائى
- [ ] تنفيذ `dir="rtl"` و `lang="ar"` على مستوى HTML
- [ ] تنفيذ Tailwind RTL utilities (`rtl:` prefix)

### 7.5 Schema Markup Architecture

**الترميزات المطلوبة:**

```jsonld
1. Organization Schema          → الصفحة الرئيسية
2. LocalBusiness Schema         → لكل موقع جغرافى (مصر, الخليج)
3. FAQPage Schema               → قسم الأسئلة الشائعة
4. SoftwareApplication Schema   → لكل نظام/حل من سابقة الأعمال
5. Service Schema               → لكل خدمة
6. BreadcrumbList Schema        → كل الصفحات الفرعية
7. Speakable Schema             → الأقسام المحسنة للبحث الصوتى
8. Article Schema               → صفحات المدونة (مرحلة لاحقة)
```

**نموذج المخرج:** `Docs/Landing/24_Schema_Markup_Spec.md`

---

## 8. التطوير البرمجى

> **الهدف:** بناء الموقع على مراحل متدرجة

### 8.1 المرحلة الأولى — الأساس (Foundation Sprint)

- [ ] إعداد بنية المشروع (بناءً على قرار SSR)
- [ ] إعداد نظام i18n والمسارات ثنائية اللغة
- [ ] بناء Landing Layout (Header + Footer + Language Switcher)
- [ ] إعداد SEO utilities (Meta Tags, OG Tags, Canonical URLs)
- [ ] إعداد Schema Markup utilities
- [ ] إعداد نظام الخطوط وربطه بالـ RTL

### 8.2 المرحلة الثانية — الأقسام الأساسية (Core Sections Sprint)

- [ ] بناء Hero Section (مع أنيميشن دقيق)
- [ ] بناء Trust Strip
- [ ] بناء Services Section (مع ربط بصفحات الخدمات)
- [ ] بناء Case Studies Section
- [ ] بناء Process Section (How We Deliver)
- [ ] بناء FAQ Section
- [ ] بناء Contact Section (مع نموذج متعدد الخطوات)

### 8.3 المرحلة الثالثة — الإبهار والتفاعل (Interactive Sprint)

- [ ] بناء AI Playground (أو نسخة مبسطة MVP منه)
- [ ] بناء Before/After Slider
- [ ] بناء Animated Stats (Count-up on scroll)
- [ ] بناء Process Timeline Animation
- [ ] بناء Scroll-triggered Animations لكل الأقسام

### 8.4 المرحلة الرابعة — الصفحات الداعمة (Supporting Pages Sprint)

- [ ] بناء صفحات الخدمات التفصيلية
- [ ] بناء صفحات دراسات الحالة
- [ ] بناء صفحات القطاعات (Industries)
- [ ] بناء صفحة "من نحن"
- [ ] بناء صفحة التواصل المستقلة
- [ ] بناء صفحة 404 مخصصة

### 8.5 المرحلة الخامسة — التكامل والتحسين (Integration Sprint)

- [ ] ربط نماذج الاتصال بالباك اند (أو خدمة خارجية مثل Formspree/Resend)
- [ ] تنفيذ التخصيص الديناميكى (Dynamic Personalization) — إن أمكن فى المرحلة الأولى
- [ ] تنفيذ PWA (Service Worker + Manifest)
- [ ] تنفيذ XML Sitemap تلقائى
- [ ] تنفيذ robots.txt
- [ ] تنفيذ hreflang annotations

---

## 9. تنفيذ SEO / GEO / AEO

> **الهدف:** ضمان اكتشاف الموقع من كل محركات البحث والذكاء الاصطناعى

### 9.1 SEO On-Page Checklist

**لكل صفحة:**
- [ ] Title Tag فريد (50-60 حرف) يحتوى الكلمة المفتاحية الرئيسية
- [ ] Meta Description فريد (150-160 حرف) يعمل كـ Ad Copy
- [ ] H1 واحد يحتوى الكلمة المفتاحية الرئيسية
- [ ] تسلسل هرمى صحيح (H1 → H2 → H3)
- [ ] Internal Links لصفحات ذات صلة
- [ ] Canonical URL
- [ ] Open Graph Tags (og:title, og:description, og:image, og:locale)
- [ ] Twitter Card Tags
- [ ] Alt Text لكل صورة (وصفى ويحتوى كلمة مفتاحية بشكل طبيعى)
- [ ] URL Structure نظيف وقابل للقراءة

### 9.2 SEO Technical Checklist

- [ ] SSR/SSG يُقدم HTML كامل لبوتات البحث
- [ ] Core Web Vitals ضمن الحدود المطلوبة
- [ ] Mobile-First Responsive Design
- [ ] HTTPS مفعل
- [ ] XML Sitemap مُقدم لـ Google Search Console
- [ ] robots.txt مُعدّ بشكل صحيح
- [ ] hreflang مُطبّق بين النسخة العربية والإنجليزية
- [ ] لا يوجد Duplicate Content بين النسختين اللغويتين
- [ ] Structured Data مُطبّق وصالح (اختبار بـ Rich Results Test)

### 9.3 GEO Implementation

- [ ] كل صفحة خدمة تحتوى Contextual Density: بيانات + إحصائيات + سياق صناعى
- [ ] المحتوى مكتوب بأسلوب يسهل على النماذج التوليدية تلخيصه
- [ ] تطبيق Brand Citations Strategy: ذكر الشركة بشكل متسق عبر الإنترنت
- [ ] نشر محتوى Thought Leadership (مرحلة لاحقة: مدونة + أوراق عمل)
- [ ] بناء وجود فى المنصات التى تثق بها النماذج (LinkedIn, Quora, Reddit, Medium)

### 9.4 AEO Implementation

- [ ] كل سؤال فى FAQ يبدأ بسؤال حقيقى يسأله العملاء
- [ ] كل إجابة تبدأ بـ Quotable Block (30-60 كلمة) واضح ومباشر
- [ ] تطبيق FAQPage Schema على قسم الأسئلة
- [ ] تطبيق Speakable Schema على الأقسام المحسنة للبحث الصوتى
- [ ] هيكلة المحتوى بأسلوب "الهرم المقلوب": إجابة → تفاصيل → سياق

---

## 10. التحليلات والقياس

> **الهدف:** قياس كل شئ لاتخاذ قرارات مبنية على البيانات

### 10.1 أدوات القياس المطلوبة

| الأداة | الغرض | الأولوية |
|--------|-------|---------|
| **Google Analytics 4 (GA4)** | قياس الزيارات والسلوك والتحويلات | أساسى |
| **Google Search Console** | مراقبة الأداء العضوى والفهرسة | أساسى |
| **Google Tag Manager** | إدارة كل Tags من مكان واحد | أساسى |
| **LinkedIn Insight Tag** | تتبع تحويلات LinkedIn وبناء Audiences | أساسى |
| **Meta Pixel + Conversions API** | تتبع تحويلات Meta وتحسين الحملات | أساسى |
| **Hotjar / Microsoft Clarity** | Heatmaps وتسجيلات الجلسات | مهم |
| **Ahrefs / SEMrush** | مراقبة ترتيب الكلمات المفتاحية | مهم |

### 10.2 الأحداث التحويلية (Conversion Events)

**المطلوب تتبعه:**
- [ ] `form_submit` — إرسال أى نموذج اتصال
- [ ] `cta_click` — النقر على أى CTA
- [ ] `lead_magnet_download` — تحميل أصل رقمى
- [ ] `demo_request` — طلب عرض توضيحى
- [ ] `consultation_booked` — حجز جلسة استشارية
- [ ] `scroll_depth` — عمق التمرير (25%, 50%, 75%, 100%)
- [ ] `playground_interact` — تفاعل مع AI Playground
- [ ] `case_study_view` — مشاهدة دراسة حالة
- [ ] `language_switch` — تغيير اللغة
- [ ] `time_on_page` — مدة البقاء فى الصفحة

### 10.3 لوحة المتابعة (Dashboard)

**المطلوب بناؤه:**
- [ ] لوحة متابعة أسبوعية تشمل: Sessions, Conversion Rate, Top Pages, Top Keywords, CWV scores
- [ ] تقرير شهرى: مقارنة الأداء بالأهداف المحددة

---

## 11. الاختبار وضمان الجودة

> **الهدف:** ضمان جودة التجربة على كل الأجهزة والمتصفحات

### 11.1 اختبار الأداء (Performance Testing)

- [ ] Google PageSpeed Insights — هدف: ≥ 90 لكل من Mobile و Desktop
- [ ] WebPageTest — تحليل Waterfall وتحديد Bottlenecks
- [ ] Lighthouse CI — اختبار تلقائى مع كل Deploy
- [ ] Core Web Vitals — التحقق من الأرقام الحقيقية (Field Data) بعد الإطلاق

### 11.2 اختبار التوافق (Compatibility Testing)

- [ ] المتصفحات: Chrome, Safari, Firefox, Edge (أحدث نسختين)
- [ ] الأجهزة: iPhone (14+), Samsung Galaxy (S23+), iPad, Desktop (1920px+)
- [ ] اختبار RTL على كل المتصفحات والأجهزة
- [ ] اختبار Mixed Content (عربى + إنجليزى فى نفس الصفحة)

### 11.3 اختبار الوصولية (Accessibility Testing)

- [ ] WCAG 2.1 Level AA كحد أدنى
- [ ] Color Contrast Ratio ≥ 4.5:1 للنصوص العادية
- [ ] Keyboard Navigation يعمل بشكل كامل
- [ ] Screen Reader compatibility (NVDA, VoiceOver)
- [ ] Focus indicators واضحة
- [ ] Alt text لكل صورة ذات معنى

### 11.4 اختبار SEO (SEO Audit)

- [ ] اختبار Structured Data بـ Google Rich Results Test
- [ ] اختبار Mobile-Friendliness بـ Google Mobile-Friendly Test
- [ ] مراجعة Google Search Console بعد الفهرسة
- [ ] التحقق من عدم وجود Broken Links
- [ ] التحقق من Canonical URLs و hreflang
- [ ] التحقق من أن كل الصفحات قابلة للفهرسة

### 11.5 اختبار التحويل (Conversion Testing)

- [ ] اختبار كل نموذج اتصال (Submit → Confirmation → Backend)
- [ ] اختبار كل CTA يعمل ويوصل للمكان الصحيح
- [ ] اختبار تتبع الأحداث فى GA4 (Real-time Reports)
- [ ] اختبار LinkedIn Insight Tag و Meta Pixel يعملان

---

## 12. الإطلاق وما بعد الإطلاق

### 12.1 قائمة ما قبل الإطلاق (Pre-Launch Checklist)

- [ ] كل المحتوى مراجع ومعتمد (AR + EN)
- [ ] كل الصور محسنة (WebP, compressed, lazy-loaded)
- [ ] Structured Data صالح
- [ ] XML Sitemap مُحدّث ومُقدم
- [ ] robots.txt مُعدّ
- [ ] SSL/HTTPS مفعل
- [ ] Redirects مُعدّة (إن وُجدت صفحات قديمة)
- [ ] Analytics Tags مثبتة ومُختبرة
- [ ] Error pages (404, 500) مصممة
- [ ] Favicon و Touch Icons مُضافة
- [ ] Open Graph Images مُعدّة لكل صفحة

### 12.2 خطة الإطلاق

- [ ] Deploy على Cloudflare (أو البيئة المحددة)
- [ ] التحقق من أن كل شئ يعمل على Production
- [ ] تقديم الموقع لـ Google Search Console
- [ ] تقديم الموقع لـ Bing Webmaster Tools
- [ ] إرسال Sitemap لمحركات البحث
- [ ] بدء مراقبة الأداء والأخطاء

### 12.3 ما بعد الإطلاق — التحسين المستمر

**الأسبوع الأول:**
- [ ] مراقبة Core Web Vitals (Field Data)
- [ ] مراقبة الفهرسة فى Google Search Console
- [ ] مراقبة أى أخطاء JavaScript أو 404s
- [ ] جمع أول بيانات سلوكية (Heatmaps, Session Recordings)

**الشهر الأول:**
- [ ] تحليل أول بيانات التحويل
- [ ] بدء A/B Testing على Hero Headlines
- [ ] بدء تحسين الصفحات بناءً على البيانات
- [ ] بدء بناء Backlinks وبرنامج Citations

**المرحلة المستمرة:**
- [ ] إضافة محتوى جديد (مدونة، دراسات حالة جديدة)
- [ ] تحسين مستمر لمعدلات التحويل (CRO)
- [ ] مراقبة وتحسين ترتيب الكلمات المفتاحية
- [ ] مراقبة الظهور فى AI Overviews
- [ ] تحديث المحتوى حسب تغيرات السوق والخوارزميات

---

## ملحق: مصفوفة المخرجات لكل مرحلة

| # | المرحلة | المخرجات | الشرط لبدء المرحلة التالية |
|---|---------|---------|---------------------------|
| 1 | الاستكشاف والبحث | Buyer Personas, Competitor Analysis, Keyword Research, Content Audit | اعتماد كل وثائق البحث |
| 2 | الاستراتيجية | Messaging Strategy, Bilingual Strategy, SEO/GEO/AEO Strategy, Conversion Strategy, Paid Traffic Strategy | اعتماد كل الاستراتيجيات |
| 3 | هندسة المعلومات | Sitemap, Page Sections Spec, User Flows | اعتماد الهيكل النهائى |
| 4 | المحتوى | كل النصوص (AR+EN), دراسات الحالة, FAQ, أصول بصرية | اعتماد المحتوى النهائى |
| 5 | UX/UI | Design System, Wireframes, High-Fidelity Designs | اعتماد التصميم النهائى |
| 6 | الهندسة التقنية | SSR Decision, Project Structure, Performance Budget, Schema Spec | اعتماد القرارات التقنية |
| 7 | التطوير | Sprint 1-5 deliverables (كود مُختبر ومُراجع) | اجتياز كل اختبارات QA |
| 8 | SEO/GEO/AEO | كل الـ Checklists منفذة ومُختبرة | اجتياز SEO Audit |
| 9 | التحليلات | كل أدوات القياس مُثبتة ومُختبرة | تأكيد وصول البيانات |
| 10 | الاختبار | كل اختبارات QA مجتازة | لا يوجد Critical Issues |
| 11 | الإطلاق | Pre-launch checklist 100% | كل العناصر مُعتمدة |
| 12 | ما بعد الإطلاق | خطة تحسين مستمرة جارية | — |

---

## ملاحظات ختامية

1. **هذه الخطة مرجعية وليست جامدة** — يمكن تعديل الأولويات بناءً على نتائج كل مرحلة
2. **الأبحاث المشار إليها** فى `Landing-page-reasearch.md` و `deep-research-report.md` هى الأساس النظرى لهذه الخطة
3. **القرار التقنى الأهم** هو اختيار نهج SSR/SSG — يجب حسمه قبل بدء أى تطوير
4. **الأولوية القصوى** هى بناء الصفحة الرئيسية (Landing Hub) أولاً ثم التوسع فى الصفحات الداعمة
5. **ثنائية اللغة ليست مرحلة لاحقة** — يجب بناؤها من اليوم الأول فى البنية التقنية
6. **كل مرحلة تنتج وثيقة** يمكن الرجوع إليها كمرجع للتنفيذ
