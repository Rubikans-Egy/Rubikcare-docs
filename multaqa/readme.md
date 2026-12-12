# الدليل التقني والمعماري الشامل — منظومة «ملتقى المعرفة» (Multaqa)

**الإصدار:** 1.0

**التاريخ:** 12 ديسمبر 2026

**إطار العمل:** .NET 10 (Clean Architecture + Minimal APIs + .NET MAUI Blazor Hybrid + Razor Class Library)

**الهدف:** مرجع تقني موحّد يوثّق بنية الحل، مسارات البيانات، قرارات التصميم، ما تم إنجازه فعلياً، وخارطة الاستكمال.

---

## 1. نظرة عامة على المنظومة وأهدافها

**«ملتقى المعرفة» (Multaqa)** هو نظام متكامل لفهرسة وتنظيم وعرض المحتوى العلمي (المواد، المحاضرات، الوثائق النصية، المقاطع القابلة للبحث، وملفات الوسائط الصوتية والمرئية والمستندات) وإتاحته عبر واجهة برمجية مركزية وتطبيق موبايل متعدد المنصات.

### المبادئ المعمارية الحاكمة

1. **Clean Architecture صارمة:** عزل كامل لمنطق الأعمال والكيانات عن قواعد البيانات وواجهات العرض.
2. **مصدر بيانات مركزي واحد (Single Source of Truth):** قاعدة بيانات مركزية تخدمها طبقة API واحدة (`Multaqa.Api`)، وتتواصل معها تطبيقات الويب والموبايل عبر HTTP/REST فقط.
3. **إعادة الاستخدام القصوى للواجهات (Shared UI):** فصل مكونات العرض عن التوجيه (`@page`) داخل مكتبة Razor Class Library (`Multaqa.SharedUI`) بحيث تعمل في تطبيق الموبايل (MAUI Blazor Hybrid) وفي الويب دون تكرار.
4. **البناء التدريجي القابل للتحقق:** بناء واختبار كل مكون واستضافته بنجاح قبل الانتقال إلى المكون التالي.

---

## 2. هيكل الحل (`Multaqa.slnx`) وتوزيع المشاريع

يتكون الحل في `E:\MD\Multaqa.Domain` من **7 مشاريع** متكاملة:

```
Multaqa.slnx
│
├── 1. Multaqa.Domain            ← الكيانات الأساسية (Entities) والقواعد الجوهرية (بلا تبعيات خارجية)
├── 2. Multaqa.Application       ← عقود الخدمات، نماذج النقل (DTOs)، وحالات الاستخدام (Use Cases)
├── 3. Multaqa.Infrastructure    ← EF Core (MultaqaDbContext)، مستودعات البيانات، وفهرسة الوسائط
├── 4. Multaqa.Api               ← واجهات REST (Minimal APIs)، نقاط النهاية، وبث الملفات (Streaming)
├── 5. Multaqa.Admin             ← لوحة الإدارة والتحكم الخلفية (Web Admin)
├── 6. Multaqa.SharedUI          ← مكتبة مكونات Blazor المشتركة (RCL) وخدمات استهلاك الـ API
└── 7. Multaqa.Mobile            ← تطبيق الموبايل (.NET 10 MAUI Blazor Hybrid)

```

### مصفوفة التبعيات المسموحة

| المشروع | يعتمد على | ممنوع أن يعتمد على |
| --- | --- | --- |
| `Multaqa.Domain` | لا شيء (Core نقي) | أي مشروع آخر أو حزم UI/DB |
| `Multaqa.Application` | `Multaqa.Domain` | `Infrastructure`، `Api`، `Mobile` |
| `Multaqa.Infrastructure` | `Multaqa.Application`، `Multaqa.Domain` | `Api`، `SharedUI`، `Mobile` |
| `Multaqa.Api` | `Multaqa.Application`، `Multaqa.Infrastructure` | `SharedUI`، `Mobile` |
| `Multaqa.Admin` | `Multaqa.Application`، `Multaqa.Infrastructure` / `SharedUI` | `Mobile` |
| `Multaqa.SharedUI` | `Multaqa.Application` | `Infrastructure`، `DbContext`، `MAUI` |
| `Multaqa.Mobile` | `Multaqa.SharedUI`، `Multaqa.Application` | `Infrastructure`، `DbContext` مباشرة |

---

## 3. طبقة البيانات والواجهات البرمجية (`Backend & API`)

### 3.1 نموذج البيانات الأساسي (`Domain` & `Infrastructure`)

* **`Subjects` (المواد العلمية):** تحتوي على الكود الفريد (`Code`)، الاسم العربي (`NameAr`)، وعدد المحاضرات المرتبطة.
* **`Lectures` (المحاضرات):** مرتبطة بالمادة عبر `SubjectCode`، وتشمل العنوان العربي (`TitleAr`)، العنوان المرجعي (`ReferenceTitle`)، والكود (`Code`).
* **`LectureDocuments` (الوثائق النصية):** نصوص وتفريغات وملخصات المحاضرة (`Title`، `DocType`، `FullContent`).
* **`LectureChunks` (مقاطع البحث):** تقسيم دلالي/نصي لمحتوى المحاضرات مع العناوين الفرعية (`SectionHeading`) لتسريع البحث النصي الدقيق.
* **`MediaResources` (موارد الوسائط):** ربط ملفات الصوت (`audio/*`) والـ `PDF` والمستندات المخزنة على الخادم (`C:\Multaqa\drive-source`) عبر مسار نسبي آمن (`RelativePath`) مع حفظ نوع الملف وحجمه.

### 3.2 نقاط النهاية البرمجية (`Multaqa.Api`)

تعمل الواجهة البرمجية على بيئة الاختبار (`[https://stageadmin.rubikcare.com/](https://stageadmin.rubikcare.com/)`) وتوفر المسارات التالية:

| المسار (Endpoint) | الوظيفة | المخرجات (`DTO`) |
| --- | --- | --- |
| `GET /api/subjects` | جلب قائمة المواد العلمية وإحصائياتها | `List<SubjectDto>` |
| `GET /api/lectures?subjectCode=&q=` | جلب محاضرات مادة محددة أو تصفيتها | `List<LectureSummaryDto>` |
| `GET /api/lectures/{id}` | جلب تفاصيل المحاضرة كاملة مع الوثائق والوسائط | `LectureDetailDto` |
| `GET /api/search?q=&subjectCode=&limit=` | البحث النصي عبر `LectureChunks` | `List<SearchResultItemDto>` |
| `GET /api/media/{id}/file` | بث مباشر للملفات الصوتية والمستندات مع `Range Processing` | `FileStream` (`enableRangeProcessing: true`) |

> **ملاحظة تقنية:** تفعيل `enableRangeProcessing: true` في نقطة بث الوسائط ضروري لتمكين مشغل الصوت (`<audio>`) في تطبيق الموبايل من التقديم والتأخير (`Seeking`) دون إعادة تحميل الملف كاملاً.

---

## 4. معمارية الواجهات المشتركة والموبايل (`SharedUI` + `MAUI Blazor Hybrid`)

### 4.1 النمط المعماري المعتمد (Architectural Pattern)

بعد مراجعة أنماط `MAUI BlazorWebView` و`Blazor PWA`، تم اعتماد **نمط الحاويات المحلية + المكونات النقية القابلة لإعادة الاستخدام**:

```
┌───────────────────────────────────────────────────────────────┐
│                  Multaqa.Mobile (MAUI Host)                   │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │  MainPage.xaml (BlazorWebView) -> Routes.razor          │  │
│  │  ┌───────────────────────────────────────────────────┐  │  │
│  │  │  Pages/*.razor (@page "/" , @page "/search" ...)  │  │  │
│  │  │  - تحقن الخدمات (CatalogApiClient, Navigation)    │  │  │
│  │  │  - تستقبل معاملات المسار (Route / Query Params)   │  │  │
│  │  │  - تمرر البيانات والأحداث (Action<T>) للمكون      │  │  │
│  │  │    │                                              │  │  │
│  │  │    ▼                                              │  │  │
│  │  │  ┌─────────────────────────────────────────────┐  │  │  │
│  │  │  │   Multaqa.SharedUI (Razor Class Library)    │  │  │  │
│  │  │  │   - مكونات UI بدون @page (SubjectsList ...) │  │  │  │
│  │  │  │   - خدمات HTTP (CatalogApiClient)           │  │  │  │
│  │  │  │   - تنسيقات RTL موحدة (wwwroot/multaqa.css) │  │  │  │
│  │  │  └─────────────────────────────────────────────┘  │  │  │
│  │  └───────────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────┘

```

### 4.2 قواعد التصميم الإلزامية في طبقة العرض

1. **فصل المسار عن المكون:** مكونات `Multaqa.SharedUI/Pages` **لا تحتوي على `@page**`؛ بل تُستضاف داخل صفحات Razor في `Multaqa.Mobile/Components/Pages` تحمل `@page`.
2. **تمرير الخدمات عبر `[Parameter]` للمكونات المشتركة:** تتلقى المكونات المشتركة `CatalogApiClient` و`MultaqaApiOptions` عبر `[Parameter]` بدلاً من `@inject` المباشر داخل المكون لتجنب مشاكل عزل حاوية `DI` في `BlazorWebView` ولضمان عمل المكون في أي بيئة استضافة.
3. **استخدام `Action` و`Action<T>` للأحداث:** تُعرّف معاملات الأحداث في المكونات المشتركة كـ `Action` أو `Action<T>` (وليس `EventCallback`) لتفادي أخطاء التحويل (`Specified cast is not valid`) عند الاستضافة في بيئات MAUI المختلفة.
4. **التوجيه عبر `AdditionalAssemblies`:** تسجيل تجميع `Multaqa.SharedUI` داخل `Routes.razor` لتمكين محرك Blazor من اكتشاف المكونات والأصول الثابتة (`_content/Multaqa.SharedUI/...`).

---

## 5. ضبط بيئة التطوير وحل تحديات البناء (`Environment & Tooling`)

تم توثيق وحل التحديات البيئية التي ظهرت أثناء تهيئة مشروع `.NET 10 MAUI` على نظام Windows:

1. **تثبيت إصدار الـ SDK (`global.json`):**
* وجود `.NET 11 SDK` بجانب `.NET 10.0.116` تسبب في اختيار CLI للإصدار 11 الذي يفتقر لحزم استهداف أندرويد الخاصة بـ `.NET 10`.
* **الحل:** إنشاء ملف `global.json` في جذر الحل (`E:\MD\Multaqa.Domain\global.json`) مثبت على `"version": "10.0.116"` مع `"rollForward": "latestPatch"`.


2. **تعارض اسم النطاق `Application` (`CS0118`):**
* وجود مشروع `Multaqa.Application` يتعارض مع فئة `Application` في `App.xaml.cs`.
* **الحل:** استخدام الاسم المؤهل الكامل `Microsoft.Maui.Controls.Application`.


3. **تحديد هدف التشغيل للأندرويد:**
* ضبط Target Framework في شريط أدوات Visual Studio على `net10.0-android` لإظهار محاكيات وأجهزة الأندرويد المتصلة، والاعتماد على تسريع البناء في Visual Studio (`Build Acceleration`) لتقليص زمن البناء إلى ~14 ثانية.



---

## 6. ملخص ما تم إنجازه حتى الآن (`Status & Milestones`)

| المكوّن / المرحلة | الحالة | التفاصيل التقنية المنجزة |
| --- | --- | --- |
| **البنية الخلفية (`Domain`, `Application`, `Infrastructure`)** | ✅ مكتمل | بناء الكيانات، `MultaqaDbContext`، نماذج النقل (`DTOs`)، ومفهرس الوسائط والوثائق |
| **الواجهة البرمجية (`Multaqa.Api`)** | ✅ مكتمل | نقاط نهاية المواد، المحاضرات، تفاصيل المحاضرة، البحث النصي، وبث الملفات `Range` |
| **لوحة الإدارة (`Multaqa.Admin`)** | ✅ مكتمل | بناء وتجميع لوحة الإدارة بنجاح ضمن الحل |
| **المكتبة المشتركة (`Multaqa.SharedUI`)** | ✅ جاهز للمرحلة 1 | بناء `MultaqaApiOptions`، `CatalogApiClient`، تنسيق `multaqa.css` (RTL)، ومكوّن `SubjectsList.razor` |
| **تطبيق الموبايل (`Multaqa.Mobile`)** | ✅ يعمل (المرحلة 1) | إنشاء المشروع على `.NET 10`، ربط الاعتمادات، ضبط `global.json`، وتجهيز `Home.razor` و`Routes.razor` |

---

## 7. خارطة الاستكمال للمراحل القادمة (`Roadmap`)

عند العودة لاستكمال التطبيق، تُنفّذ الخطوات التالية بنفس المنهجية التدريجية (مكوّن ← صفحة حاوية ← اختبار):

1. **المرحلة 1 — التحقق النهائي من شاشة المواد (`SubjectsList`):**
* التأكد من ظهور بطاقات المواد الثمانية من `[https://stageadmin.rubikcare.com](https://stageadmin.rubikcare.com)` داخل `Home.razor` على محاكي/جهاز الأندرويد.


2. **المرحلة 2 — شاشة محاضرات المادة (`SubjectLecturesView`):**
* إنشاء مكون `SubjectLecturesView.razor` في `Multaqa.SharedUI/Pages` (بدون `@page`) مع تصفية فورية للمحاضرات.
* إنشاء صفحة حاوية `SubjectLectures.razor` في `Multaqa.Mobile/Components/Pages` بالمسار `@page "/subjects/{SubjectCode}/lectures"`.


3. **المرحلة 3 — شاشة تفاصيل المحاضرة والوسائط (`LectureDetailView`):**
* إنشاء مكون `LectureDetailView.razor` في `Multaqa.SharedUI/Pages` بتبويبين (النصوص والوثائق + الملفات والوسائط مع مشغل `<audio>` وروابط PDF).
* إنشاء صفحة حاوية `LectureDetail.razor` في `Multaqa.Mobile/Components/Pages` بالمسار `@page "/lectures/{LectureId:int}"`.


4. **المرحلة 4 — شاشة البحث الشامل (`KnowledgeSearchView`):**
* إنشاء مكون `KnowledgeSearchView.razor` في `Multaqa.SharedUI/Pages` للبحث عبر `LectureChunks` مع فلترة حسب المادة.
* إنشاء صفحة حاوية `Search.razor` في `Multaqa.Mobile/Components/Pages` بالمسار `@page "/search"`.
