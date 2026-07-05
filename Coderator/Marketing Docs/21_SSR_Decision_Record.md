# SSR / SSG Decision Record

## حالة القرار

**Recommended**

## تاريخ القرار

2026-03-14

---

## 1. المشكلة

الموقع التسويقى المطلوب لـ Coderator يحتاج إلى:

- SEO قوى
- GEO / AEO readiness
- صفحات ثنائية اللغة قابلة للفهرسة
- metadata و schema و sitemap مرنة
- أداء سريع على الموبايل

بينما الـ frontend الحالى مبنى كـ:

- Vite SPA
- React
- `createBrowserRouter`
- authenticated app-first structure

وهذا واضح من الملفات الحالية:

- `frontend/package.json`
- `frontend/vite.config.ts`
- `frontend/src/app/router.tsx`

### الواقع الحالى تقنيًا

- `build` يعتمد على `vite build`
- الـ routing مبنى على `createBrowserRouter`
- التطبيق الحالى مصمم للمستخدم الداخلى بعد تسجيل الدخول
- لا توجد طبقة SSR أو SSG للصفحات التسويقية

---

## 2. لماذا هذا القرار مهم؟

لأن الصفحة التسويقية لا تحتاج فقط إلى UI جيد، بل تحتاج:

- HTML readable من البداية
- سرعة فى تحميل المحتوى أعلى الطية
- إمكانية توليد metadata و schema لكل صفحة
- دعم مسارات `AR` و `EN`
- بنية مناسبة لتوليد sitemap و hreflang

الاعتماد على CSR وحده فى هذا السياق يضعف:

- indexability
- AI readability
- snippet quality
- page performance perception

---

## 3. الأهداف التقنية المطلوبة

- فصل واضح بين الموقع التسويقى والتطبيق الداخلى
- public pages يمكن prerender / SSR لها
- app الداخلية تستمر دون تعطيل
- دعم bilingual routing
- تقليل مخاطرة العبث بالتطبيق القائم

---

## 4. الخيارات التى تم تقييمها

## الخيار A: الإبقاء على Vite SPA الحالية + إضافة صفحات تسويقية CSR فقط

### المزايا

- أقل تغيير مبدئى
- أسرع من حيث بدء الكود

### العيوب

- HTML غير مثالى للفهرسة والاستخراج
- يحتاج workarounds كثيرة للـ SEO
- أقل مناسبة لـ GEO / AEO
- يخلط بين منطق التطبيق الداخلى والموقع التسويقى

### الحكم

**غير موصى به**

---

## الخيار B: Vite SPA + prerender / static snapshot للصفحات التسويقية

### المزايا

- أقل تغيير من التحول الكامل إلى framework جديد
- قد يعطى HTML جاهزًا للصفحات الثابتة

### العيوب

- مناسب فقط للحالات الأبسط
- إدارة bilingual metadata و dynamic growth أصعب
- لا يمنح نفس راحة التطوير الخاصة بالمواقع التسويقية الحديثة
- يمكن أن يتحول إلى patchwork تقنى مع الوقت

### الحكم

**مقبول كخطة بديلة، لكنه ليس الاختيار المرجعى**

---

## الخيار C: Retrofit للـ Vite الحالية إلى SSR solution / framework mode

### المزايا

- يحافظ على React
- قد يبقى جزء من البنية الحالية

### العيوب

- تعقيد هندسى أعلى
- مزج منطق dashboard app مع public marketing app
- مخاطرة أعلى على استقرار التطبيق الحالى
- يحتاج إعادة تنظيم routing و build pipeline بشكل أعمق

### الحكم

**ليس الخيار الأفضل للمرحلة الحالية**

---

## الخيار D: بناء Marketing Site منفصلة باستخدام Next.js مع الإبقاء على التطبيق الحالى كما هو

### المزايا

- React-based، أى لا يخرج عن المنظومة الفكرية الحالية
- SSR / SSG / metadata / sitemap / image handling / route-based generation جاهزة بشكل ناضج
- ممتاز لصفحات marketing ثنائية اللغة
- يسمح بفصل واضح بين public site و internal app
- أقل مخاطرة على التطبيق القائم

### العيوب

- وجود سطح front-end إضافى
- يحتاج تنظيم نشر routing بين marketing site و `/app`
- يحتاج بعض العمل لتوحيد design tokens أو shared assets

### الحكم

**الخيار الموصى به**

---

## الخيار E: بناء Marketing Site منفصلة باستخدام Astro + React Islands

### المزايا

- أداء ممتاز جدًا
- static-first بطبيعته
- مناسب للمواقع التسويقية

### العيوب

- framework إضافى أقل مباشرة لفريق React التقليدى
- قد يزيد منحنى التعلم
- أقل ملاءمة إذا كان الفريق يريد البقاء فى React ecosystem بشكل مباشر جدًا

### الحكم

**خيار قوى تقنيًا، لكنه ليس الخيار المرجعى الأول**

---

## 5. القرار المعتمد

### القرار

**اعتماد Hybrid Frontend Architecture**

بحيث:

- التطبيق الحالى يبقى كما هو كـ Vite SPA للمسارات الداخلية
- الموقع التسويقى يُبنى كـ public marketing app منفصلة تدعم SSR / SSG
- الإطار الموصى به لهذه الطبقة التسويقية هو **Next.js**

---

## 6. كيف يبدو هذا القرار معماريًا؟

```text
repo/
├── frontend-app/ or current frontend/         -> Vite SPA for /app
├── marketing-site/                            -> Next.js public site for /ar and /en
└── backend/                                   -> Nest.js APIs
```

أو داخل نفس هيكل الواجهة لاحقًا:

```text
frontend/
├── app-spa/                                   -> current internal app
└── marketing/                                 -> next.js public site
```

### التوزيع الوظيفى

- `/ar/...` و `/en/...` -> marketing app
- `/app/...` -> internal Vite app

---

## 7. لماذا هذا هو القرار الأفضل لـ Coderator؟

### 7.1 لأنه يحقق أهداف التسويق بدون كسر التطبيق الحالى

التطبيق الداخلى الحالى له طبيعة مختلفة:

- authenticated
- permission-heavy
- app shell
- dashboard-first

بينما الموقع التسويقى يحتاج:

- public routing
- SEO primitives
- content-first architecture
- marketing performance optimization

### 7.2 لأنه يخدم SEO / GEO / AEO بشكل مباشر

- static or server-rendered HTML
- per-page metadata
- sitemap generation
- hreflang support
- schema output per route

### 7.3 لأنه أقل مخاطرة

بدل أن نعيد بناء النظام القائم أو نحمّله concerns تسويقية، نفصل بين:

- app product surface
- marketing acquisition surface

---

## 8. ما الذى لا نوصى به؟

لا نوصى بـ:

- وضع الصفحة التسويقية داخل نفس SPA الحالية كمجرد route جديدة CSR
- تحميل `createBrowserRouter` الحالية مسئولية public SEO site
- تأجيل قرار الرندر ثم محاولة علاج SEO لاحقًا بحلول جزئية

---

## 9. تبعات القرار

## 9.1 تبعات إيجابية

- public pages أكثر قابلية للفهرسة
- مرونة أعلى فى بناء bilingual structure
- سهولة أكبر فى توسيع الموقع بالمحتوى والموارد
- فصل واضح بين conversion funnel والتطبيق الداخلى

## 9.2 تبعات سلبية / تكلفة

- هناك app front-end ثانية يجب إدارتها
- قد نحتاج تنظيمًا أوضح للـ deployment
- قد نحتاج توحيد shared assets بين السطحين

---

## 10. متطلبات التنفيذ الناتجة عن القرار

- تحديد مكان marketing app فى الـ repo
- تحديد routing / proxy strategy بين الموقع العام والتطبيق
- توحيد branding tokens والأصول
- ربط النماذج أو الـ forms بالـ backend أو service مناسبة
- بناء bilingual routing من البداية

---

## 11. خطة بديلة إذا تعذر Next.js

إذا فُرض البقاء داخل البنية الحالية فقط، فالخطة البديلة تكون:

- استخدام Vite مع prerender أو SSR للصفحات التسويقية فقط
- إبقاء `/app` كما هو
- التعامل مع marketing pages كبنية منفصلة قدر الإمكان داخل نفس المشروع

### لكن

هذه ليست التوصية المرجعية، بل fallback option.

---

## 12. ما الذى يعنى هذا للـ implementation لاحقًا؟

عند بدء التنفيذ الفعلى:

- لا نبدأ بتصميم الصفحة فقط
- نبدأ أولًا بحسم بنية المشروع public vs app
- نحدد deployment path
- ثم ننفذ landing hub وصفحات الخدمات على architecture قابلة للنمو

---

## 13. Acceptance Criteria

يُعتبر القرار ناجحًا إذا حقق:

- public pages rendered HTML ready
- `/ar` و `/en` functioning as first-class routes
- `/app` remains isolated and stable
- metadata / schema / sitemap generation سهلة
- performance strong on mobile

---

## 14. القرار المرجعى النهائى

**Recommended path:**  
Keep the current internal application as a Vite SPA, and build the public marketing website as a separate Next.js SSR/SSG surface for `/ar` and `/en`, while routing the existing product under `/app`.

### الصياغة العربية المرجعية

**المسار الموصى به:**  
الإبقاء على التطبيق الداخلى الحالى كـ Vite SPA، وبناء الموقع التسويقى العام كسطح مستقل يدعم SSR / SSG باستخدام Next.js، مع فصل مسارات `/ar` و `/en` للموقع العام عن `/app` الخاصة بالتطبيق.

