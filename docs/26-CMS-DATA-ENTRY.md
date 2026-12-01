# 26 — CMS + Data Entry + Content Scheduling (Unified Edition)

**الإصدار:** 1.0 (Draft)
**آخر تحديث:** 2 ديسمبر 2026
**الحالة:** 🟡 مسودة — تُراجع قبل التنفيذ
**الجمهور:** فريق التطوير + AI Assistants
**المرجع الإلزامي:** يُقرأ قبل أي تطوير يتعلق بـ PSP Data Entry أو Content Scheduling أو CMS.

---

## 📌 الجزء صفر: الفلسفة والرؤية (نص المؤلف الحرفي)

> **⚠️ ملاحظة:** هذا القسم يحتوي على **نص الكاتب الحرفي** — دون إعادة صياغة.

### 0.1 الرؤية العامة
> "نظام إدارة المحتوى (CMS) يُفتح من موقع الويب، ويتم اختيار وحدة الأعمال (PSP، Clinic OS، B2B، B2C، إلخ)، ثم اختيار برنامج الدعم أو الحملة التسويقية الخاصة، ثم رفع المحتوى المطلوب نشره. ويتم إعداد نموذج إدخال البيانات من قبل الشركة المنظمة للبرنامج كجزء من إعداد البرنامج. ويتم جدولة عرض المحتوى (مثلاً: ملفات متعلقة بأسبوع الحمل الخاص بالسيدة الحامل تظهر في الأسبوع المحدد فقط)."

**الترجمة التقنية:**
- **CMS** = وحدة مستقلة، تُلحق بأي وحدة أعمال عبر `SourceEntityID + PointSystemTypeID` (نفس نمط نظام النقاط).
- **Data Entry** = نموذج يُعرّفه المشرف (الشركة/العيادة) ضمن البرنامج.
- **Content Scheduling** = ربط المحتوى (روابط، فيديوهات، ملفات) ببيانات المريض (مثل: تاريخ الحمل) لعرضه في الوقت المناسب.
- **Multi-Medication Dispensing** = دعم توليد توكنات متعددة عند وجود أكثر من دواء في نفس البرنامج.

### 0.2 المبدأ الأساسي
> "نظام النقاط يُلحق بأي وحدة أعمال. ونظام CMS يجب أن يكون بنفس المنطق — ميزة قابلة للإلحاق بأي خدمة (PSP، Clinic OS، B2B، B2C، إلخ)."

---

## 🎯 الجزء الأول: نظرة عامة تقنية

| المكون | الوصف | الحالة |
|:---|:---|:---:|
| **CMS Core** | إدارة المحتوى (روابط، فيديوهات، ملفات) + الجدولة | 🟡 (جداول موجودة، UI مفقود) |
| **Data Entry Forms** | تعريف الحقول (من الشركة) + إدخال القيم (من المريض) | ✅ (Backend) / 🟡 (UI جزئي) |
| **Content Scheduling** | ربط المحتوى ببيانات المريض (عبر `AnchorDataEntryID`) | 🟡 (Backend موجود، لا يتم تصفية العرض حسب الوقت) |
| **Multi-Medication Dispensing** | توليد توكنات متعددة لكل دواء | 🟡 (Backend موجود، يحتاج ربط UI) |

---

## 🎯 الجزء الثاني: نموذج البيانات (Data Model)

### 2.1 الجداول الأساسية

| الجدول | الدور | الموقع |
|:---|:---|:---|
| `PSPProgramLinks` | المحتوى المرتبط بالبرنامج (روابط، فيديوهات، ملفات) | `Domain/Entities/PSP/Config/` |
| `PSPRequiredDataEntry` | تعريف الحقول المطلوبة (من الشركة) | `Domain/Entities/PSP/Config/` |
| `PSPPatientDataEntries` | قيم الحقول المدخلة (من المريض) | `Domain/Entities/PSP/Config/` |
| `PSPReminder` | التذكيرات الناتجة عن الجدولة | `Domain/Entities/PSP/Execution/` |
| `PSPeRX` | رأس الوصفة الإلكترونية (يمكن أن تحتوي على عدة `PSPeRXItem`) | `Domain/Entities/psp/` |
| `PSPeRXItem` | تفاصيل الأدوية (واحد لكل دواء) | `Domain/Entities/psp/` |
| `PSPDispensation` | توكنات الصرف (واحد لكل `PSPeRXItem`) | `Domain/Entities/psp/` |

### 2.2 الحقول الحرجة في `PSPProgramLinks` (الجدولة)

| العمود | النوع | الوصف |
|:---|:---:|:---|
| `IsScheduled` | `bool` | هل المحتوى مجدول؟ (إذا `false` يظهر دائمًا) |
| `TriggerType` | `int` | 1=Time-Based, 2=Event-Based |
| `AnchorDataEntryID` | `int?` | FK → `PSPRequiredDataEntry` (الحقل الذي يُستخدم كتاريخ مرجعي) |
| `StartAfterDays` | `int?` | عدد الأيام بعد التاريخ المرجعي |
| `FrequencyDays` | `int?` | تكرار العرض (0 = مرة واحدة) |

### 2.3 مخطط ERD (مبسط)

```
PSPProgram (الحملة)
  ├── PSPProgramLinks (المحتوى)
  │   ├── IsScheduled
  │   ├── TriggerType
  │   ├── AnchorDataEntryID → PSPRequiredDataEntry
  │   └── StartAfterDays / FrequencyDays
  │
  ├── PSPRequiredDataEntry (تعريف الحقول)
  │   └── PSPPatientDataEntries (قيم المريض)
  │       ├── CaseID → PSPPatients
  │       └── Value (القيمة)
  │
  └── PSPReminder (التذكيرات)
      ├── CaseID
      ├── ReferenceType = 6 (Content)
      ├── ReferenceID → PSPProgramLink.LinkID
      └── ReminderDate

PSPeRX (رأس الوصفة)
  └── PSPeRXItem (تفاصيل الأدوية)
      └── PSPDispensation (توكنات الصرف)
```

---

## 🎯 الجزء الثالث: دورة حياة البيانات (Data Entry Lifecycle)

### 3.1 إعداد النموذج (من الشركة)

```
1. الشركة تفتح PSP Program Details (من الويب)
   ↓
2. تختار "إعداد البيانات المطلوبة"
   ↓
3. تملأ النموذج (عنوان الحقل، النوع، إلزامي؟، ...)
   ↓
4. POST /api/psp/programs/{programId}/required-data
   ↓
5. PSPRequiredDataEntry (سجل جديد)
   ↓
6. عند إعداد المحتوى المجدول:
   - تختار "محتوى مجدول"
   - تحدد AnchorDataEntryID (مثلاً "أسبوع الحمل")
   - تحدد StartAfterDays (مثلاً 0 = يظهر فورًا)
   - تحدد FrequencyDays (0 = مرة واحدة)
```

### 3.2 إدخال البيانات (من المريض)

```
1. المريض يشترك في البرنامج (عبر كود REF- أو دعوة مندوب)
   ↓
2. يُوجَّه إلى PatientRequiredDataEntryPage (إذا كان IsLocked = false)
   ↓
3. GET /api/psp/patient/{participationId}/required-data
   ↓
4. يعرض النموذج (PSPRequiredDataEntry + القيم الحالية)
   ↓
5. المريض يملأ البيانات ويضغط "حفظ"
   ↓
6. POST /api/psp/patient/{participationId}/required-data
   ↓
7. SubmitRequiredDataHandler:
   - يحفظ PSPPatientDataEntries
   - يستدعي GenerateRemindersForScheduledContentAsync
   ↓
8. GenerateRemindersForScheduledContentAsync:
   - يقرأ PSPProgramLink حيث IsScheduled = true
   - يقرأ PSPPatientDataEntries (خاصة AnchorDataEntryID)
   - يحسب ReminderDate (بناءً على StartAfterDays + FrequencyDays)
   - يُنشئ PSPReminder (Status = 1 = Pending)
   ↓
9. IsLocked = true (لأن البيانات اكتملت)
   ↓
10. المريض يُوجَّه إلى PspDetailPage
```

### 3.3 عرض المحتوى المجدول (المشكلة الحالية)

**الوضع الحالي:**
- `PspDetailComponent` يعرض كل `PSPProgramLinks` (بغض النظر عن `IsScheduled` أو `ReminderDate`).
- لا يوجد تصفية حسب `ReminderDate`.

**الوضع المطلوب:**
- عرض المحتوى فقط إذا كان `ReminderDate <= DateTime.UtcNow` (أو `IsScheduled = false`).
- إخفاء المحتوى إذا لم يحن موعده بعد.

**الحل:**
في `PspDetailComponent`، عند جلب `PSPProgramLinks`، يجب تصفيتها:
```csharp
var activeLinks = _program.Links
    .Where(l => !l.IsScheduled || l.ReminderDate <= DateTime.UtcNow)
    .ToList();
```

**⚠️ ملاحظة:** `PSPProgramLinks` لا يحتوي حاليًا على `ReminderDate`. التذكيرات موجودة في `PSPReminder`. لذلك، يجب إما:
- (أ) إضافة `ReminderDate` إلى `PSPProgramLink` (أسهل).
- (ب) ربط `PSPProgramLink` بـ `PSPReminder` عبر `ReferenceID` (أكثر مرونة).

---

#### الجزء 3.4: منطق جدولة المحتوى (Content Scheduling Logic) — جديد

**المبدأ:** اتباع نفس منطق تذكيرات الأدوية (Dispensation Plan → Reminder Schedule).

**الخطوات:**
1. **تعريف النموذج (من الشركة):**
   - تحدد الشركة حقل "التاريخ المرجعي" (مثلاً "تاريخ آخر دورة شهرية").
   - `PSPRequiredDataEntry`: `DataEntryType = 5` (Date)، `IsMandatory = true`، `RequiredTiming = 1` (Before).
2. **إدخال البيانات (من المريض):**
   - المريض يدخل التاريخ (مثلاً `2026-12-01`).
   - `PSPPatientDataEntries.Value = "2026-12-01"`.
3. **ربط المحتوى بالتاريخ المرجعي (من الشركة):**
   - `PSPProgramLink`:
     - `IsScheduled = true`.
     - `AnchorDataEntryID = <ID الحقل المرجعي>`.
     - `StartAfterDays = 0` (أو `StartAfterWeeks = 12` — انظر أدناه).
     - `FrequencyDays = 7` (تكرار أسبوعي).
4. **حساب التذكيرات (عند حفظ بيانات المريض):**
   - `GenerateRemindersForScheduledContentAsync`:
     - يقرأ `PSPPatientDataEntries` للحقل المرجعي → `anchorDate`.
     - يحسب `firstTrigger = anchorDate + StartAfterDays`.
     - يحسب التكرارات: `firstTrigger + (n * FrequencyDays)` حتى `programEndDate` (أو سنة واحدة كحد أقصى).
     - يُنشئ `PSPReminder` لكل تاريخ (Status = 1 = Pending).
5. **عرض المحتوى:**
   - `PspDetailComponent` يعرض `PSPProgramLink` فقط إذا كان `ReminderDate <= DateTime.UtcNow` (أو `IsScheduled = false`).
   - التذكيرات تُرسل عبر `Notification Hub` (أو تُعرض في `PspDetailComponent` كبطاقات).

**الفرق عن تذكيرات الأدوية:**
- تذكيرات الأدوية تُبنى على `PSPDispensationPlan` (خطة صرف) + `PSPDispensation` (توكنات).
- تذكيرات المحتوى تُبنى على `PSPRequiredDataEntry` (تاريخ مرجعي) + `PSPProgramLink` (محتوى مجدول).

**إضافة مقترحة (لتبسيط الإعداد):**
- إضافة حقل `StartAfterWeeks` (int?) إلى `PSPProgramLink`، بحيث يمكن للشركة تحديد "الأسبوع 12" مباشرة، بدلاً من حساب الأيام.
- في `GenerateRemindersForScheduledContentAsync`، إذا كان `StartAfterWeeks` موجوداً، يُحسب `firstTrigger = anchorDate + (StartAfterWeeks * 7)`.

**ملاحظة:** هذا التعديل يتطلب Migration (إضافة حقل `StartAfterWeeks` إلى `PSPProgramLink`).

---


## 🎯 الجزء الرابع: توليد توكنات الصرف (Multi-Medication Dispensing)

### 4.1 الوضع الحالي

- `PSPeRX` (رأس الوصفة) يمكن أن يحتوي على عدة `PSPeRXItem` (أدوية).
- `PSPDispensation` يُنشأ لكل `PSPeRXItem` (ولكن في `PSPEnrollmentService` و `ClinicReferralService`، يتم إنشاء `PSPDispensation` واحد فقط لكل `PSPeRX`، وليس لكل `PSPeRXItem`).
- `GenerateNextToken` في `DispenseController` يُنشئ توكنًا واحدًا.

### 4.2 الوضع المطلوب

- `PSPDispensation` يجب أن يُنشأ لكل `PSPeRXItem` (لأن كل دواء يحتاج توكنًا خاصًا).
- عند الصرف في الصيدلية، يمكن للمريض/الصيدلي اختيار الأدوية التي يريد صرفها (أو استبعاد بعضها).

### 4.3 الحل المقترح

1. **في `PSPEnrollmentService.EnrollUserInProgramAsync` و `ClinicReferralService.EnrollViaReferralAsync`:**
   - إنشاء `PSPDispensation` لكل `PSPeRXItem` (وليس واحدًا لكل `PSPeRX`).
   - إضافة `PSPeRXItemID` إلى `PSPDispensation` (FK).

2. **في `DispenseController` (أو Endpoint جديد `api/dispense/available-tokens`):**
   - إرجاع قائمة التوكنات المتاحة (لكل دواء).
   - عند الصرف، يختار المستخدم الأدوية (أو يستبعد بعضها).

3. **في `PSPDispensation`:**
   - إضافة `IsSelected` (bool) أو `Status = "SELECTED"`.
   - إضافة `PSPeRXItemID` (FK) لتحديد الدواء.

---

## 🎯 الجزء الخامس: CMS (Content Management System) — الإلحاق بوحدات الأعمال

### 5.1 الفكرة

نظام CMS يجب أن يكون **مستقلًا** عن PSP، ويُستخدم بنفس نمط نظام النقاط:
- `SourceEntityID` = معرف الحملة (PSP Program، Clinic Campaign، B2B Campaign، إلخ).
- `PointSystemTypeID` (أو `BusinessUnitTypeID`) = نوع وحدة الأعمال.

### 5.2 الجداول المقترحة (جديدة)

| الجدول | الدور |
|:---|:---|
| `CMSContents` | المحتوى (روابط، فيديوهات، ملفات) |
| `CMSSchedules` | الجدولة (ربط المحتوى بالبيانات) |
| `CMSBusinessUnitTypes` | أنواع وحدات الأعمال (PSP=1, Clinic=2, B2B=3, B2C=4) |

### 5.3 تدفق العمل (Workflow)

```
1. Super Admin / Company Admin يفتح CMS (من الويب)
   ↓
2. يختار وحدة الأعمال (PSP / Clinic / B2B / B2C)
   ↓
3. يختار الحملة (مثلاً PSP Program ID=29)
   ↓
4. يرفع المحتوى (ملف، رابط، فيديو)
   ↓
5. (اختياري) يجدول المحتوى:
   - يختار AnchorDataEntryID (مثلاً "أسبوع الحمل")
   - يحدد StartAfterDays
   - يحدد FrequencyDays
   ↓
6. يُحفظ في CMSContents + CMSSchedules
   ↓
7. عند عرض المحتوى للمريض/المستخدم:
   - يُقرأ CMSContents حيث SourceEntityID = programId
   - يُصفّى حسب CMSSchedules (إذا كان مجدولاً)
   - يُعرض المحتوى النشط فقط
```

### 5.4 العلاقة مع PSPProgramLinks

**⚠️ ملاحظة:** `PSPProgramLinks` موجود بالفعل، ويؤدي دورًا مشابهًا. يمكن:
- (أ) استخدام `PSPProgramLinks` كأساس، وإضافة الجدولة إليه (بدلاً من إنشاء `CMSContents`).
- (ب) إنشاء `CMSContents` منفصل، ونقل البيانات تدريجيًا.

**التوصية:** الخيار (أ) أسرع وأقل تكلفة، لأن `PSPProgramLinks` موجود ويعمل. يمكن إضافة `IsScheduled` و `TriggerType` و `AnchorDataEntryID` إليه (إذا لم تكن موجودة). ثم توسيعه لاحقًا لدعم وحدات أعمال أخرى عبر `SourceEntityID`.

---

## 🎯 الجزء السادس: الملفات المتأثرة (Files Map)

### 6.1 Backend (API)

| الملف | الدور |
|:---|:---|
| `Api.Web/Controllers/PSP/PspController.cs` | Endpoints لإعداد النموذج (Program Required Data) |
| `Api.Web/Controllers/PSP/PSPPatientDataController.cs` | Endpoints لإدخال البيانات (Patient Required Data) |
| `Api.Web/Controllers/PSP/PSPContentController.cs` | (جديد) Endpoints لإدارة المحتوى |
| `Api.Web/Controllers/Pharmacy/DispenseController.cs` | Endpoints لتوليد التوكنات |

### 6.2 Application / Infrastructure

| الملف | الدور |
|:---|:---|
| `Application/UseCases/PSP/PatientDataEntries/*` | Handlers للبيانات |
| `Application/Services/PSP/PSPEnrollmentService.cs` | اشتراك المريض (إنشاء eRx + Tokens) |
| `Application/Services/Clinic/ClinicReferralService.cs` | اشتراك عبر كود REF- |
| `Infrastructure/UseCases/PSP/PatientDataEntries/SubmitRequiredDataHandler.cs` | حفظ البيانات + جدولة التذكيرات |
| `Infrastructure/UseCases/PSP/PatientDataEntries/GetRequiredDataHandler.cs` | جلب البيانات + حالة القفل |

### 6.3 Shared.UI (Client)

| الملف | الدور |
|:---|:---|
| `Shared.UI/Components/PSP/PatientRequiredDataEntryView.razor` | نموذج إدخال البيانات (المريض) |
| `Shared.UI/Components/PSP/Patient/PspDetailComponent.razor` | تفاصيل البرنامج (المريض) |
| `Shared.UI/Components/PSP/ProgramDetailsComponent.razor` | تفاصيل البرنامج (الطبيب/الصيدلي) |

### 6.4 Mobile (MAUI)

| الملف | الدور |
|:---|:---|
| `Mobile/Features/PSP/Patient/Views/PatientRequiredDataEntryPage.xaml.cs` | حاوية صفحة إدخال البيانات |
| `Mobile/Features/PSP/Patient/Views/PspDetailFlow.xaml.cs` | حاوية تفاصيل البرنامج (المريض) |
| `Mobile/ViewModels/ScanTokenViewModel.cs` | معالجة مسح الكود (توجيه المريض) |

---

## 🎯 الجزء السابع: المشاكل المعروفة (Known Issues)

| # | المشكلة | السبب | الحل المقترح |
|:---|:---|:---|:---|
| 1 | عرض المحتوى المجدول دائمًا (وليس حسب الموعد) | لا يوجد تصفية في `PspDetailComponent` | إضافة تصفية حسب `ReminderDate` |
| 2 | عدم توليد توكنات متعددة | `PSPEnrollmentService` يُنشئ `PSPDispensation` واحد لكل `PSPeRX` | إنشاء `PSPDispensation` لكل `PSPeRXItem` |
| 3 | عدم وجود واجهة CMS | CMS غير موجود (فقط `PSPProgramLinks`) | توسيع `PSPProgramLinks` أو إنشاء `CMSContents` |
| 4 | حقل `HasRequiredData` غير موجود في `PatientProgramDetailsResponse` | قد لا يكون موجودًا | إضافته إلى الـ DTO والـ API |

| 5 | عرض المحتوى المجدول دائمًا (وليس حسب الموعد) | لا يوجد تصفية في `PspDetailComponent` | إضافة تصفية حسب `ReminderDate` (أو `StartAfterDays`/`StartAfterWeeks`) |
| 6 | عدم وجود ربط بين `PSPProgramLink` و `PSPReminder` | `PSPReminder` موجود، لكن `PSPProgramLink` لا يعرض `ReminderDate` | إضافة `ReminderDate` إلى `PSPProgramLink` (أو ربطه بـ `PSPReminder` عبر `ReferenceID`) |

---

## 🎯 الجزء الثامن: خطة التنفيذ (Roadmap)

| # | المهمة | الأولوية | الحالة |
|:---|:---|:---:|:---:|
| 1 | إضافة تصفية المحتوى حسب `ReminderDate` | 🔴 عالية | ⏳ |
| 2 | إنشاء `PSPDispensation` لكل `PSPeRXItem` | 🔴 عالية | ⏳ |
| 3 | إضافة `IsScheduled`/`TriggerType`/`AnchorDataEntryID` إلى `PSPProgramLinks` (إن لم تكن موجودة) | 🟠 متوسطة | 🟡 |
| 4 | إنشاء واجهة CMS في الويب | 🟠 متوسطة | ⏳ |
| 5 | دعم وحدات أعمال أخرى في CMS | 🟡 منخفضة | ⏳ |

---

## 🔗 الجزء التاسع: روابط ذات صلة

- `05-psp-system.md` — نظام PSP
- `06-POINTS.md` — نظام النقاط (نمط `SourceEntityID + PointSystemTypeID`)
- `09-API-GUIDE.md` — Endpoints
- `13-MAUI.md` — تطوير MAUI

---

## 📝 الجزء العاشر: سجل التغييرات

| الإصدار | التاريخ | التغييرات |
|:---:|:---|:---|
| 1.0 | 2 ديسمبر 2026 | الإصدار الأولي — مسودة |

---

© 2026 RubikCare — للاستخدام الداخلي
```
