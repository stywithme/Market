# Coderator Sitemap

## الهدف

تحديد هيكل الموقع التسويقى النهائى المقترح، مع:

- فصل واضح بين الموقع التسويقى والتطبيق الداخلى
- دعم ثنائى اللغة
- دعم SEO / GEO / AEO
- قابلية التوسع مستقبلًا

---

## المدخلات التى بُنيت عليها هذه الوثيقة

- `Docs/Landing/05_Messaging_Strategy.md`
- `Docs/Landing/06_Bilingual_Strategy.md`
- `Docs/Landing/07_SEO_GEO_AEO_Strategy.md`
- `Docs/Landing/08_Conversion_Strategy.md`
- `Docs/Landing/09_Paid_Traffic_Strategy.md`
- `Docs/Landing/Portfolio.md`

---

## 1. المبادئ الحاكمة للهيكل

- الصفحة الرئيسية ليست الصفحة الوحيدة المسؤولة عن كل النوايا
- كل خدمة أساسية يجب أن تمتلك صفحة مستقلة
- كل قطاع أولوية يجب أن يمتلك صفحة مستقلة أو شبه مستقلة
- دراسات الحالة ليست ملحقًا، بل طبقة أساسية فى الهيكل
- التطبيق الداخلى يجب أن يبقى منفصلًا بوضوح عن الموقع التسويقى

---

## 2. الهيكل العام المعتمد

```text
coderator.com/
├── /                       -> مدخل محايد أو تفضيل لغة
├── /ar/                   -> Arabic landing hub
├── /en/                   -> English landing hub
├── /ar/services/
├── /en/services/
├── /ar/solutions/
├── /en/solutions/
├── /ar/industries/
├── /en/industries/
├── /ar/case-studies/
├── /en/case-studies/
├── /ar/resources/
├── /en/resources/
├── /ar/about/
├── /en/about/
├── /ar/contact/
├── /en/contact/
├── /app/...               -> التطبيق الداخلى القائم
├── /sitemap.xml
└── /robots.txt
```

---

## 3. الفصل بين الموقع التسويقى والتطبيق

### القرار

التطبيق الحالى يجب أن يعيش تحت مسار واضح مثل:

```text
/app/login
/app/dashboard
/app/...
```

### لماذا؟

- فصل نية الزائر التسويقى عن المستخدم الداخل للنظام
- منع تشويش الـ navigation والـ routing
- دعم فهرسة الصفحات التسويقية بدون تعارض مع صفحات التطبيق

---

## 4. الصفحات الأساسية عند الإطلاق

## 4.1 الصفحة الرئيسية

| اللغة | المسار |
|---|---|
| العربية | `/ar/` |
| الإنجليزية | `/en/` |

### الهدف

- تعريف الكيان
- عرض القيمة
- توجيه الزائر للخدمة أو دراسة الحالة أو CTA

---

## 4.2 صفحات الخدمات

### الخدمات الأساسية المقترحة

| الخدمة | AR Route | EN Route |
|---|---|---|
| Custom Business Systems | `/ar/services/custom-business-systems` | `/en/services/custom-business-systems` |
| Generative AI Integration | `/ar/services/generative-ai-integration` | `/en/services/generative-ai-integration` |
| AI Agents and Intelligent Assistants | `/ar/services/ai-agents-and-assistants` | `/en/services/ai-agents-and-assistants` |
| Operations Automation and Integrations | `/ar/services/operations-automation-and-integrations` | `/en/services/operations-automation-and-integrations` |

### صفحة فهرس الخدمات

| اللغة | المسار |
|---|---|
| العربية | `/ar/services/` |
| الإنجليزية | `/en/services/` |

---

## 4.3 صفحات القطاعات

### القطاعات الموصى بها عند الإطلاق

| القطاع | AR Route | EN Route |
|---|---|---|
| Healthcare / Pharma | `/ar/industries/healthcare-pharma` | `/en/industries/healthcare-pharma` |
| Retail / Ecommerce | `/ar/industries/retail-ecommerce` | `/en/industries/retail-ecommerce` |
| Education / Learning Operations | `/ar/industries/education-learning-operations` | `/en/industries/education-learning-operations` |
| Service Businesses / Customer Operations | `/ar/industries/service-business-operations` | `/en/industries/service-business-operations` |

### صفحة فهرس القطاعات

| اللغة | المسار |
|---|---|
| العربية | `/ar/industries/` |
| الإنجليزية | `/en/industries/` |

---

## 4.4 صفحات الحلول التنفيذية عالية النية

### الصفحات الموصى بها

| الصفحة | AR Route | EN Route |
|---|---|---|
| Ride Hailing and Delivery Platforms | `/ar/solutions/ride-hailing-and-delivery-platforms` | `/en/solutions/ride-hailing-and-delivery-platforms` |
| Arabic AI Chatbot for Service Businesses | `/ar/solutions/arabic-ai-chatbot-for-service-businesses` | `/en/solutions/arabic-ai-chatbot-for-service-businesses` |
| Pharmacy Management and Healthcare Operations Systems | `/ar/solutions/pharmacy-management-and-healthcare-operations-systems` | `/en/solutions/pharmacy-management-and-healthcare-operations-systems` |
| Ecommerce Operations and Shopify Integration | `/ar/solutions/ecommerce-operations-and-shopify-integration` | `/en/solutions/ecommerce-operations-and-shopify-integration` |
| Education Operations and Learning Platforms | `/ar/solutions/education-operations-and-learning-platforms` | `/en/solutions/education-operations-and-learning-platforms` |

### صفحة فهرس الحلول

| اللغة | المسار |
|---|---|
| العربية | `/ar/solutions/` |
| الإنجليزية | `/en/solutions/` |

---

## 4.5 صفحات دراسات الحالة

### دراسات الحالة الموصى بها عند الإطلاق

| الدراسة | AR Route | EN Route |
|---|---|---|
| Pharmgy | `/ar/case-studies/pharmgy` | `/en/case-studies/pharmgy` |
| Sardi Chatbot | `/ar/case-studies/sardi-chatbot` | `/en/case-studies/sardi-chatbot` |
| Omnichannel AI Inbox | `/ar/case-studies/omnichannel-ai-inbox` | `/en/case-studies/omnichannel-ai-inbox` |
| Alustadh Academy | `/ar/case-studies/alustadh-academy` | `/en/case-studies/alustadh-academy` |
| Three | `/ar/case-studies/three-shopify-operations` | `/en/case-studies/three-shopify-operations` |

### صفحة فهرس سابقة الأعمال

| اللغة | المسار |
|---|---|
| العربية | `/ar/case-studies/` |
| الإنجليزية | `/en/case-studies/` |

---

## 4.6 الصفحات التعريفية والثابتة

| الصفحة | AR Route | EN Route |
|---|---|---|
| About | `/ar/about/` | `/en/about/` |
| Contact | `/ar/contact/` | `/en/contact/` |
| Resources | `/ar/resources/` | `/en/resources/` |
| Thank You | `/ar/thank-you/` | `/en/thank-you/` |
| 404 | `/ar/404` | `/en/404` |

---

## 4.7 صفحات العروض والموارد

### الأولويات عند الإطلاق

| الأصل / العرض | AR Route | EN Route |
|---|---|---|
| AI Integration Opportunity Audit | `/ar/resources/ai-integration-opportunity-audit` | `/en/resources/ai-integration-opportunity-audit` |
| Capability Snapshot / Vendor Pack | `/ar/resources/capability-snapshot` | `/en/resources/capability-snapshot` |

---

## 5. الصفحات التى نؤجلها للمرحلة التالية

| الصفحة | السبب |
|---|---|
| Blog / Insights | تحتاج cadence تحريرية واضحة |
| Security / Compliance page مستقلة | مهمة لكن يمكن دمج نسختها الأولى داخل About / FAQ / service pages |
| Compare / Why Coderator page | مفيدة لاحقًا بعد وجود traffic وحجم مقارنة أعلى |
| AI Governance page | مهمة، لكن يمكن تأجيلها لما بعد تثبيت الأساس |
| Country-specific pages | تؤجل حتى تظهر حاجة فعلية من الحملات أو SEO |

---

## 6. خريطة الملاحة الرئيسية

### التوصية للموقع التسويقى

#### الملاحة العلوية

- Services
- Industries
- Case Studies
- About
- Contact
- Language Switcher
- Primary CTA

### ملاحظات

- لا نزيد عناصر الـ nav مبكرًا
- لا نضع `Resources` كعنصر رئيسى عند الإطلاق إذا كانت الأصول قليلة
- يمكن إظهاره فى الـ footer أو داخل CTA sections

---

## 7. علاقة الصفحات ببعضها

### Home links to:

- 4 service pages
- 3 إلى 5 solution pages
- 3 إلى 5 case studies
- 2 إلى 4 industry pages
- contact
- audit offer

### Service pages link to:

- 1 إلى 2 case studies
- 1 إلى 2 industry pages
- FAQ fragments
- contact / book call

### Solution pages link to:

- 1 core service page على الأقل
- 1 case study ذات صلة إن وجدت
- contact / discovery CTA

### Industry pages link to:

- relevant services
- relevant case studies
- CTA واضح

### Case study pages link to:

- service page الأساسية
- industry page المرتبطة
- CTA من نوع "Need something similar?"

---

## 8. خريطة التنفيذ المرحلى

## Phase 1 - Must Launch

- Home
- 4 service pages
- 3 solution pages على الأقل
- 3 industry pages على الأقل
- 4 case studies على الأقل
- About
- Contact
- Resources index
- 1 lead magnet page

## Phase 2 - Growth

- المزيد من case studies
- additional industry pages
- more offer pages
- blog / insights

---

## 9. الهيكل النهائى المقترح

```text
/
├── ar/
│   ├── index
│   ├── services/
│   │   ├── index
│   │   ├── custom-business-systems
│   │   ├── generative-ai-integration
│   │   ├── ai-agents-and-assistants
│   │   └── operations-automation-and-integrations
│   ├── solutions/
│   │   ├── index
│   │   ├── ride-hailing-and-delivery-platforms
│   │   ├── arabic-ai-chatbot-for-service-businesses
│   │   ├── pharmacy-management-and-healthcare-operations-systems
│   │   ├── ecommerce-operations-and-shopify-integration
│   │   └── education-operations-and-learning-platforms
│   ├── industries/
│   │   ├── index
│   │   ├── healthcare-pharma
│   │   ├── retail-ecommerce
│   │   ├── education-learning-operations
│   │   └── service-business-operations
│   ├── case-studies/
│   │   ├── index
│   │   ├── pharmgy
│   │   ├── sardi-chatbot
│   │   ├── omnichannel-ai-inbox
│   │   ├── alustadh-academy
│   │   └── three-shopify-operations
│   ├── resources/
│   │   ├── index
│   │   ├── ai-integration-opportunity-audit
│   │   └── capability-snapshot
│   ├── about
│   ├── contact
│   └── thank-you
│
├── en/
│   ├── index
│   ├── services/
│   │   ├── index
│   │   ├── custom-business-systems
│   │   ├── generative-ai-integration
│   │   ├── ai-agents-and-assistants
│   │   └── operations-automation-and-integrations
│   ├── solutions/
│   │   ├── index
│   │   ├── ride-hailing-and-delivery-platforms
│   │   ├── arabic-ai-chatbot-for-service-businesses
│   │   ├── pharmacy-management-and-healthcare-operations-systems
│   │   ├── ecommerce-operations-and-shopify-integration
│   │   └── education-operations-and-learning-platforms
│   ├── industries/
│   │   ├── index
│   │   ├── healthcare-pharma
│   │   ├── retail-ecommerce
│   │   ├── education-learning-operations
│   │   └── service-business-operations
│   ├── case-studies/
│   │   ├── index
│   │   ├── pharmgy
│   │   ├── sardi-chatbot
│   │   ├── omnichannel-ai-inbox
│   │   ├── alustadh-academy
│   │   └── three-shopify-operations
│   ├── resources/
│   │   ├── index
│   │   ├── ai-integration-opportunity-audit
│   │   └── capability-snapshot
│   ├── about
│   ├── contact
│   └── thank-you
│
├── app/
│   ├── login
│   ├── dashboard
│   ├── workspace/:resourceKey
│   └── reports
│
├── sitemap.xml
└── robots.txt
```

---

## 10. معايير القبول

يُعتبر الـ sitemap جاهزًا للاعتماد إذا:

- كان الفصل بين التسويق والتطبيق واضحًا
- كانت كل الخدمات الأساسية ممثلة بصفحات مستقلة
- كانت هناك صفحات case studies حقيقية وليست صفحة portfolio عامة فقط
- كان هناك تماثل واضح بين `AR` و `EN`
- كانت بنية الروابط صالحة للنمو دون إعادة هيكلة كبيرة لاحقًا

---

## 11. القرار المرجعى

البنية النهائية للموقع يجب أن تعتمد على:

- `AR` و `EN` كنسختين مستقلتين
- `Home + Services + Industries + Case Studies + Resources + Contact`
- فصل `/app/` عن التسويق
- Hub and Spoke structure يخدم SEO و GEO و AEO والتحويل معًا

