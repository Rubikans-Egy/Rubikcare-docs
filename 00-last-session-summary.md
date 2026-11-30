# 📊 ملخص الجلسة — [التاريخ: 28 نوفمبر 2026]

## 🎯 هدف الجلسة
استكمال تدفق "تسجيل زيارة العيادة عبر QR" من البداية للنهاية، وإصلاح المشاكل التقنية التي ظهرت أثناء الاختبار، وتأسيس محرك التذكيرات التعليمية (Educational Reminders Engine) المبني على البيانات المرنة للمريض، ثم توثيق النتائج.

---

## ✅ ما تم إنجازه (مكتمل 100%)

### 1️⃣ إصلاح مشكلة "الصفحة البيضاء" في `ClinicVisitConfirmPage`
**الأعراض:** صفحة بيضاء فارغة عند مسح QR لزيارة العيادة.
**السبب الجذري:**
- `ClinicVisitConfirmView.razor` كان يعتمد على `@inject IApiService`، بينما الحاوية كانت تمرر `ApiService` كـ `Parameter` — وهذا تناقض يسبب استثناءً صامتاً في `BlazorWebView`.
- الحاوية كانت تستخدم `[QueryProperty]` بدلاً من `IQueryAttributable`، مما قد يؤدي لاستدعاء `LoadBlazorComponent()` قبل اكتمال التهيئة.

**الحل المطبق (مطابق للنمط الناجح `EnrollClinicReferralFlow`):**
- إزالة `@inject IApiService` من المكون، وإضافة `[Parameter] public IApiService? ApiService { get; set; }`.
- تعديل الحاوية لتنفيذ `IQueryAttributable` واستدعاء `LoadBlazorComponent()` داخل `ApplyQueryAttributes`.
- إضافة `SafeAsyncAction` للـ `OnBack`.

**الملفات المتأثرة:**
- `Shared.UI/Components/Clinic/ClinicVisitConfirmView.razor`
- `Mobile/Features/Clinic/Views/ClinicVisitConfirmPage.xaml.cs`

---

### 2️⃣ إصلاح مشكلة 401 Unauthorized في `ConfirmVisit`
**الأعراض:** عند الضغط على "تأكيد الزيارة"، كان الـ Endpoint يرجع `401` برسالة "يجب تسجيل الدخول لتأكيد الزيارة".
**السبب الجذري:**
- `ClaimTypes.NameIdentifier` في التوكن يحتوي على **`AspNetUserID` (GUID)** وليس `UserProfileID` (int).
- الكود كان يحاول `int.TryParse` على GUID → يفشل → يرجع `Unauthorized`.
- الـ `UserProfileID` الفعلي موجود في claim باسم **`userProfileId`** (بقيمة `15`).

**الحل المطبق:**
- تعديل `ClinicVisitsController.cs` ليبحث عن `userProfileId` (وأسماء بديلة) بدلاً من `ClaimTypes.NameIdentifier`.
- حذف `[AllowAnonymous]` المؤقت واستعادة `[Authorize]`.

**الملفات المتأثرة:**
- `Api.Web/Controllers/Clinic/ClinicVisitsController.cs`

---

### 3️⃣ إضافة "عداد الزيارات" (Visits Count) لكارت المريض
**الهدف:** عرض عدد زيارات المريض في العيادة بجانب بيانات الصرف.

**التعديلات:**
- `ClinicPatientDto.cs`: إضافة حقل `public int VisitsCount { get; set; }`.
- `GetClinicPatientsHandler.cs`: إضافة استعلام `GroupBy` على `ClinicVisits` لجلب عدد الزيارات لكل مريض.
- `ClinicPatientsList.razor`: إضافة سطر لعرض 🗓️ `@patient.VisitsCount` بجانب 💊 `TotalDispensations`.
- إضافة مفتاح الترجمة `CLINIC_PATIENTS.VISITS` (عربي: "زيارات" / إنجليزي: "Visits") في جدول `Resources`.

**الملفات المتأثرة:**
- `Application/DTOs/Clinic/ClinicPatientDto.cs`
- `Infrastructure/UseCases/Clinic/Patients/GetClinicPatientsHandler.cs`
- `Shared.UI/Components/Clinic/ClinicPatientsList.razor`
- جدول `Resources` (SQL)

---

### 4️⃣ إضافة منطق "الحد الأدنى 7 أيام بين الزيارات"
**الهدف:** منع تسجيل زيارات متتالية لنفس المريض في نفس العيادة خلال أقل من 7 أيام.

**التعديلات:**
- `ConfirmVisitByPatientHandler.cs`: إضافة استعلام لجلب آخر زيارة `CHECKED_IN` للمريض في العيادة، ومقارنة `ActualVisitDateTime` بالتاريخ الحالي.
- إضافة ثابت `MinDaysBetweenVisits = 7` (قابل للتعديل مستقبلاً من إعدادات العيادة).
- عند الفشل: يرجع `Success = false` مع رسالة تفصيلية (تاريخ آخر زيارة + عدد الأيام المتبقية).

**الملفات المتأثرة:**
- `Infrastructure/UseCases/Clinic/Visits/ConfirmVisitByPatientHandler.cs`

---

### 5️⃣ إظهار رسالة الفشل في واجهة المريض
**الهدف:** عرض رسالة منع الزيارة المتتالية (400 BadRequest) للمريض بدلاً من بقائها في اللوج.

**التعديلات:**
- `ClinicVisitConfirmView.razor`: إضافة بلوك `<div class="dp-booking-error">` يظهر عند `!_visitConfirmed && !string.IsNullOrEmpty(_visitConfirmMessage)` — باللون الأحمر مع أيقونة تحذير.

**الملفات المتأثرة:**
- `Shared.UI/Components/Clinic/ClinicVisitConfirmView.razor`

---

### 6️⃣ إصلاح ظهور المريض في قائمة `ClinicPatientsList`
**الأعراض:** المريض (PatientProfileID = 15) سجل زيارة في العيادة (ClinicID = 1261)، لكنه لا يظهر في قائمة المرضى.
**السبب الجذري:**
- `GetClinicPatientsHandler` كان يشترط `InvitationMethod == "STATIC_REFERRAL"` — بينما المريض الحقيقي دخل عبر `InvitationMethod = 'CODE'` (دعوة فردية).
- كلاهما يجب أن يظهر في القائمة.

**الحل المطبق:**
- إزالة شرط `InvitationMethod == "STATIC_REFERRAL"` من الاستعلام.
- الاعتماد فقط على `InvitedByOrganizationID == query.ClinicId` (المريض مرتبط بالعيادة).

**الملفات المتأثرة:**
- `Infrastructure/UseCases/Clinic/Patients/GetClinicPatientsHandler.cs`

---

### 7️⃣ نموذج البيانات المرنة (PatientRequiredDataEntry) — مكتمل
**الهدف:** عرض نموذج للمريض لملء البيانات المطلوبة من شركة الأدوية (مثل: أسبوع الحمل، السن).

**ما تم إنجازه:**
- **الواجهة (Shared.UI):** إنشاء `PatientRequiredDataEntryView.razor` (يعتمد على `IApiService` كـ `Parameter` — النمط الذهبي).
- **الحاوية (MAUI):** إنشاء `PatientRequiredDataEntryPage.xaml` + `.xaml.cs` (باستخدام `IQueryAttributable`).
- **الربط:** تعديل `PspEntry.razor` لتوجيه المريض إلى صفحة البيانات إذا كان `RequiresDataEntry = true`.
- **تعديل الـ Backend:**
  - إضافة `NewParticipationId` و `RequiresDataEntry` إلى `PspEntryResponse`.
  - إضافة `ICheckRequiresDataEntryHandler` (في Infrastructure) للتحقق من وجود بيانات مطلوبة.
  - تعديل `PspController.Entry.cs` لاستخدام الـ Handler الجديد.
- **تعديل DTOs:** تحديث `VerifyCodeResponse` و `PspUiService` لدعم الحقلين الجديدين.

**الملفات المتأثرة:**
- `Shared.UI/Components/PSP/PatientRequiredDataEntryView.razor`
- `Mobile/Features/PSP/Patient/Views/PatientRequiredDataEntryPage.xaml` + `.xaml.cs`
- `Shared.UI/Components/PSP/PspEntry.razor`
- `Api.Web/Controllers/PSP/PspController.Entry.cs`
- `Application/DTOs/PSP/PspEntryResponse.cs`
- `Application/UseCases/PSP/PatientDataEntries/ICheckRequiresDataEntryHandler.cs` + `CheckRequiresDataEntryHandler.cs`
- `Shared.UI/Models/VerifyCodeResponse.cs`
- `Mobile/Services/PspUiService.cs`

---

### 8️⃣ تأسيس محرك التذكيرات التعليمية (Educational Reminders Engine)
**الهدف:** إرسال تذكيرات تلقائية للمريض بالمحتوى التعليمي (ملفات PDF) في بداية كل أسبوع حمل، بناءً على البيانات التي أدخلها.

**القرارات المعمارية:**
- استخدام `PSPProgramLink` (الموجود) لتخزين المحتوى التعليمي (بدلاً من جدول جديد).
- إضافة حقول جدولة إلى `PSPProgramLink`:
  - `IsScheduled`: هل هذا المحتوى مجدول؟
  - `TriggerType`: نوع المشغّل (1=Time-Based, 2=Medication, 3=Test, 4=Clinical-Event).
  - `FrequencyDays`: كل كام يوم.
  - `StartAfterDays`: يبدأ بعد كام يوم.
  - `AnchorDataEntryID`: ربط بـ `PSPRequiredDataEntry` (للتاريخ المرجعي — FK قوي).
  - `LinkedMedicationID`, `LinkedTestID`, `DaysBeforeEvent` (للمستقبل).
- **الـ Migration:** `FixAnchorDataKeyToAnchorDataEntryID` (تحويل `AnchorDataKey` من string إلى int?).

**ما تم إنجازه:**
- **الكيان:** تعديل `PSPProgramLink.cs` (إضافة الحقول + Navigation Property).
- **المحرك (Handler):** تعديل `SubmitRequiredDataHandler.cs` لإضافة دالة `GenerateRemindersForScheduledContentAsync` التي:
  - تقرأ التاريخ المرجعي من `PSPPatientDataEntry`.
  - تحسب `triggerDate` (تاريخ + `StartAfterDays`).
  - تنشئ `PSPReminder` (ReminderType=6، Educational) مع Idempotency check.
- **الـ Job:** إنشاء `EducationalReminderJob.cs` (Hangfire) لإرسال الإشعارات عبر `INotificationService.SendToUserWithDataAsync` مع `ActionUrl = link.Url`.

**الملفات المتأثرة:**
- `Domain/Entities/PSP/PSPProgramLink.cs`
- `Infrastructure/UseCases/PSP/PatientDataEntries/SubmitRequiredDataHandler.cs`
- `Infrastructure/Jobs/Notification/EducationalReminderJob.cs`
- `Infrastructure/Migrations/[Timestamp]_FixAnchorDataKeyToAnchorDataEntryID.cs`

---

## 📋 المهام المتبقية (بالترتيب)

### 🟢 المرحلة أ: استكمال دورة الزيارة (مكتملة ✅)
- [x] إصلاح الصفحة البيضاء.
- [x] إصلاح 401 Unauthorized.
- [x] إضافة VisitsCount للكارت.
- [x] منع الزيارات المتتالية (7 أيام).
- [x] إظهار رسالة الفشل.
- [x] إصلاح ظهور المرضى في القائمة.

### 🟢 المرحلة ب: البيانات المرنة (PatientRequiredDataEntry) — مكتملة ✅
- [x] إنشاء `PatientRequiredDataEntryView.razor`.
- [x] إنشاء `PatientRequiredDataEntryPage.xaml` (MAUI).
- [x] تعديل `PspEntry.razor` للتوجيه.
- [x] إضافة `RequiresDataEntry` في `PspEntryResponse`.
- [x] اختبار E2E.

### 🟢 المرحلة ج: محرك التذكيرات التعليمية (Backend) — مكتمل ✅
- [x] تعديل `PSPProgramLink` (Scheduling Fields).
- [x] Migration `FixAnchorDataKeyToAnchorDataEntryID`.
- [x] تعديل `SubmitRequiredDataHandler` (توليد التذكيرات).
- [x] إنشاء `EducationalReminderJob`.

### 🔴 المرحلة د: واجهة شركة الأدوية (Web) — لم تبدأ
**الهدف:** تمكين شركة الأدوية من رفع ملفات PDF وتحديد `IsScheduled` و `AnchorDataEntryID`.

| # | المهمة | المخرج | الاعتماد |
|---|---|---|---|
| D1 | إنشاء `PSPProgramLinksTab.razor` (أو تعديل `PSPStep_Links.razor`) لإضافة حقول الجدولة. | واجهة ويب | Backend جاهز |
| D2 | تعديل Endpoint `POST /api/psp/programs/{programId}/links` لاستقبال الحقول الجديدة. | API | D1 |
| D3 | إضافة منطق رفع ملفات PDF (في `wwwroot/uploads`). | Endpoint + UI | — |
| D4 | اختبار E2E: شركة ترفع ملفاً → مريضة تدخل بياناتها → التحقق من إنشاء `PSPReminder`. | تأكيد | D1-D3 |

### 🟠 المرحلة هـ: واجهة المريض (عرض PDF) — لم تبدأ
| # | المهمة | المخرج |
|---|---|---|
| E1 | إنشاء `PregnancyWeekContentPage.razor` (لعرض ملف PDF). | مكون Blazor |
| E2 | ربط `ActionUrl` في الإشعار بالصفحة. | ربط |
| E3 | اختبار E2E: إشعار → ضغط → فتح PDF. | تأكيد |

### 🔵 المرحلة و: توثيق وتنظيف نهائي
| # | المهمة | الحالة |
|---|---|---|
| F1 | تحديث `docs/00B-PROJECT-BACKLOG.md` (S08.1 + Gaps). | ⏳ |
| F2 | تحديث `docs/13-maui-development-guide.md` (النمط الذهبي). | ✅ مكتمل |
| F3 | تحديث `docs/05-psp-system.md` (Educational Reminders Engine). | ⏳ |
| F4 | تحديث `last-session-summary.md` (هذا الملف). | ✅ مكتمل |
| F5 | Commit نهائي للجلسة. | ⏳ |

---

## 🗂️ جدول الملفات المرتبطة (للمراجعة السريعة)

| الملف | الغرض | ملاحظة |
|---|---|---|
| `ClinicVisitConfirmView.razor` | واجهة تأكيد الزيارة | يعتمد على `[Parameter]` IApiService |
| `ClinicVisitsController.cs` | Endpoint التأكيد | يبحث عن `userProfileId` |
| `ConfirmVisitByPatientHandler.cs` | منطق التأكيد | قاعدة 7 أيام |
| `ClinicPatientDto.cs` | DTO | يحتوي على `VisitsCount` |
| `GetClinicPatientsHandler.cs` | استعلام القائمة | بدون شرط `InvitationMethod` |
| `PatientRequiredDataEntryView.razor` | واجهة البيانات المرنة | النمط الذهبي |
| `PspEntry.razor` | توجيه بعد الاشتراك | يدعم `RequiresDataEntry` |
| `PSPProgramLink.cs` | المحتوى التعليمي | يحتوي على حقول الجدولة |
| `SubmitRequiredDataHandler.cs` | محرك التذكيرات | Time-Based (حالياً) |
| `EducationalReminderJob.cs` | Job الإشعارات | Hangfire |

---

## 📌 دروس مستفادة (Lessons Learned)
1. **BlazorWebView في MAUI:** لا تستخدم `@inject` لخدمات MAUI (مثل `IApiService`) — مررها كـ `Parameter` (13-MAUI §2.3).
2. **`[QueryProperty]` vs `IQueryAttributable`:** استخدم `IQueryAttributable` في الصفحات التي تعتمد على `BlazorWebView` — لضمان التهيئة بعد اكتمال `InitializeComponent()`.
3. **`ClaimTypes.NameIdentifier` ≠ `UserProfileID`:** في نظام RubikCare، `NameIdentifier` هو `AspNetUserID` (GUID)، و`UserProfileID` (int) في claim منفصل اسمه `userProfileId`.
4. **أخطاء 401 من الـ Controller:** قد تأتي الرسالة العربية من داخل الـ Controller (وليس من `[Authorize]`) — راجع الـ claims دائماً.
5. **استعلامات القوائم:** لا تقيدها بشروط `InvitationMethod` الصارمة — استخدم معايير الربط الأساسية (مثل `InvitedByOrganizationID`).
6. **فصل التذكيرات عن الإشعارات:** نظام التذكيرات (`PSPReminders`) هو "المُخطِّط"، ونظام الإشعارات (`INotificationService`) هو "المُرسِل". لا تخلط بينهما.
7. **محرك التذكيرات (MVP):** بدأنا بـ `TriggerType = 1` (Time-Based) فقط، مع ترك الحقول الأخرى (`LinkedMedicationID`, `LinkedTestID`) جاهزة للتوسع المستقبلي.

---

## ⏭️ الخطوة التالية
البدء في **المرحلة د: واجهة شركة الأدوية (Web)** — لإضافة `IsScheduled` و `AnchorDataEntryID` ورفع ملفات PDF، ثم **المرحلة هـ: واجهة المريض (عرض PDF)**.

---
## 📋 ملحق: خطة المهمة القادمة — Content Hub & Scheduling UI

### 1. الهدف الاستراتيجي (Strategic Goal)
تحويل "المحتوى التعليمي والتذكيرات" من ميزة مدمجة داخل وحدة PSP إلى **ميزة عامة (Feature)** تظهر في القائمة الديناميكية (Dynamic Menu)، ويمكن ربطها بأي وحدة أعمال (PSP, B2B, B2C, ClinicOS) عبر "حملة" (SourceEntityID + ModuleTypeID)، مع واجهة مستخدم موحدة (Content Hub) لإدارة المحتوى وجدولته. (متوافق مع `03-dynamic-menus.md` §0.2 و `06-points.md` §0.1).

### 2. الوضع الحالي (Current State — ما تم إنجازه)
#### ✅ Backend (مكتمل ومختبر):
- **الكيانات:** `PSPProgramLink` (بعد إضافة حقول الجدولة: `IsScheduled`, `TriggerType`, `FrequencyDays`, `StartAfterDays`, `AnchorDataEntryID`, `LinkedMedicationID`, `LinkedTestID`, `DaysBeforeEvent`).
- **الـ Migration:** `FixAnchorDataKeyToAnchorDataEntryID` (تم تطبيقه).
- **محرك التذكيرات:** `SubmitRequiredDataHandler.GenerateRemindersForScheduledContentAsync` (Time-Based فقط حالياً).
- **الـ Job:** `EducationalReminderJob` (Hangfire) — جاهز للتسجيل.
- **الـ Interface:** `INotificationService` (يوفر `SendToUserWithDataAsync`).

#### 🟡 Frontend (جزئي):
- واجهة `PatientRequiredDataEntryView.razor` (مكتملة).
- واجهة `PspEntry.razor` (توجه إلى صفحة البيانات).
- **لا توجد واجهة لإدارة المحتوى من جهة الشركة.**

### 3. المطلوب (Requirements — ما يجب إنجازه)
#### أ. واجهة إدارة المحتوى (Content Hub) — في `Rubikcare.Web`
- **صفحة جديدة:** `ContentHub.razor` (أو `PSPProgramLinks.razor` مؤقتاً).
- **تظهر في:** القائمة الديناميكية لشركة الأدوية (مثل `LoyaltyHub.razor`).
- **الوظائف:**
  1. عرض قائمة المحتوى الحالي (من `PSPProgramLink`) مع فلاتر (البرنامج، نوع المحتوى).
  2. زر "إضافة محتوى جديد" يفتح Modal أو صفحة فرعية.
  3. في النموذج:
     - **وحدة الأعمال (Module):** Dropdown (PSP, B2B, ClinicOS) — حالياً PSP فقط.
     - **الحملة (Campaign):** Dropdown ديناميكي (PSPPrograms).
     - **عنوان المحتوى (Title).**
     - **رابط الملف (Url)** — أو رفع ملف PDF (في `wwwroot/uploads`).
     - **الجمهور المستهدف (TargetAudience):** Patient, Doctor, Pharmacist, All.
     - **Checkbox:** "تفعيل التذكير (IsScheduled)".
     - **إذا مُفعل:** تظهر حقول إضافية (TriggerType, AnchorDataEntryID, StartAfterDays).
  4. زر "حفظ" يستدعي API.

#### ب. الـ Backend المطلوب:
- **تعديل `PSPProgramLinksController`** (أو إنشاء `ContentController`):
  - `GET /api/psp/programs/{programId}/links` (موجود — يحتاج فلترة).
  - `POST /api/psp/programs/{programId}/links` (يحتاج تحديث لاستقبال الحقول الجديدة).
- **إضافة Endpoint لرفع الملفات:** `POST /api/content/upload` (اختياري — يمكن استخدام `wwwroot/uploads` الحالي).

#### ج. واجهة المريض (عرض PDF) — في `Shared.UI` + `MAUI`
- **صفحة `PregnancyWeekContentPage.razor`** — تعرض ملف PDF (عبر `<iframe>` أو رابط تحميل).
- **ربط `ActionUrl`** في الإشعار بهذه الصفحة (عند الضغط على الإشعار).
- **اختبار E2E:** إشعار → ضغط → فتح PDF.

### 4. خطة التنفيذ (Implementation Plan)
| الخطوة | المهمة | المخرج | الاعتماد |
|---|---|---|---|
| **1** | فحص `MenuItems` / `SystemMenus` (لإضافة `CONTENT_HUB` كـ `MenuItem`) | فهم كيفية إضافة عنصر جديد | — |
| **2** | إنشاء `ContentHub.razor` (صفحة عرض المحتوى) | واجهة ويب | 1 |
| **3** | تعديل `PSPProgramLinksController` (أو `ContentController`) لاستقبال الحقول الجديدة | API جاهز | 2 |
| **4** | إنشاء `ContentForm.razor` (Modal لإضافة/تعديل المحتوى) | واجهة ويب | 3 |
| **5** | ربط `ContentHub` بالـ API (GET/POST) | ربط كامل | 4 |
| **6** | إنشاء `PregnancyWeekContentPage.razor` (لعرض PDF) | واجهة مريض | 5 |
| **7** | تسجيل `EducationalReminderJob` في `Program.cs` | Hangfire | 6 |
| **8** | اختبار E2E كامل | تأكيد | 7 |

### 5. الاعتمادات (Dependencies)
- `MenuItems` / `SystemMenus` (لإضافة `CONTENT_HUB`).
- `PSPProgramLinksController` (أو `ContentController`).
- `wwwroot/uploads` (لتخزين ملفات PDF).
- `INotificationService` (موجود).

### 6. المخاطر (Risks)
- **خطر 1:** تعديل `PSPProgramLink` بشكل كبير قد يؤثر على الاستعلامات الحالية. (التخفيف: إبقاء الحقول الجديدة `nullable`).
- **خطر 2:** رفع ملفات PDF قد يحتاج مساحة تخزين كبيرة. (التخفيف: وضع حد أقصى للحجم).
- **خطر 3:** ربط الإشعارات بالصفحات في MAUI يحتاج اختباراً دقيقاً. (التخفيف: اختبار E2E قبل التسليم).

### 7. الملفات المتوقعة (Expected Files)
- `Rubikcare.Web/Components/Pages/Content/ContentHub.razor`
- `Rubikcare.Web/Components/Pages/Content/ContentForm.razor` (أو Modal)
- `Shared.UI/Components/Content/PregnancyWeekContentPage.razor`
- `Api.Web/Controllers/PSP/PSPProgramLinksController.cs` (أو `ContentController.cs`)
- `Infrastructure/Jobs/Notification/EducationalReminderJob.cs` (موجود — يحتاج تسجيل).

### 8. معايير القبول (Acceptance Criteria)
- [ ] شركة الأدوية تفتح `ContentHub` من القائمة الديناميكية.
- [ ] يمكنها إضافة محتوى جديد (مع `IsScheduled` و `AnchorDataEntryID`).
- [ ] المريضة تدخل "تاريخ آخر دورة" في `PatientRequiredDataEntryPage`.
- [ ] النظام ينشئ `PSPReminder` (Educational) في قاعدة البيانات.
- [ ] `EducationalReminderJob` يرسل إشعاراً للمريضة.
- [ ] المريضة تضغط الإشعار → يفتح ملف PDF.

---
## آخر تحديث بتاريخ 30 نوفمبر 

### 📋 ملخص جلسة العمل: تدفق الاشتراك في برامج الدعم (PSP)

#### ✅ ما تم إنجازه (مكتمل):
1. **إصلاح عطل رفع الملفات (Content Hub):**
   - تم تشخيص المشكلة (404 للملفات القديمة).
   - تم تأكيد عمل النظام الحالي بعد النشر، وتم الاتفاق على عدم تغييره لتجنب التعقيد، مع توثيق نمط `IStorageService` كتحسين مستقبلي.
2. **إصلاح مسار البرنامج (Route):**
   - تم تصحيح اسم المسار في `StartedJourney.razor` من `PspDetailPage` إلى `PspDetailFlow`، ونجح الانتقال.
3. **تحديث المنطق الخلفي (Backend) لـ `RequiresDataEntry`:**
   - تم إصلاح `CheckRequiresDataEntryHandler` ليعتمد على جدول `PSPParticipations` بدلاً من `PSPPatient.ParticipationID` (تطبيقاً لقاعدة `R4`).
   - تم تعديل المنطق ليُرجع `true` في حال وجود أي حقل نشط لم يقم المريض بإدخاله (الخيار الذي وافقت عليه).
4. **تحديث واجهة الاشتراك (PspEntry):**
   - تم فصل الصفحة إلى مكونين: `PspMyProgramsTab` (لعرض البرامج) و `PspEnrollTab` (لإدخال الكود).
   - تم إضافة مكون `PspConsentBox` منفصل لعرض الشروط وإخلاء المسؤولية (بنص ثابت ومؤقت لحين بناء جدول السياسات).
   - تم حل مشكلة "الصفحة البيضاء" في MAUI (كانت بسبب استدعاء `RootComponents.Clear()` في `OnAppearing`، وتم إصلاحها للعمل بشكل صحيح).
   - تم إضافة ملفات CSS منفصلة لضمان التنظيم (رغم أنها أضيفت ككتلة واحدة في البداية، إلا أنك قمت بتنظيمها في ملفات).
5. **دليل الأدوية (Medicine Guide):**
   - تم التحقق من قاعدة البيانات (البيانات موجودة وصحيحة) وتأكدنا أن المشكلة كانت في تمرير الخصائص، وتم إصلاح التمرير الأساسي.

---

#### 🔴 ما لم يكتمل أو يحتاج اختباراً :

1. **رابط "مراجعة بياناتي" في تفاصيل البرنامج:**
   - تمت إضافة الكود الخاص به (الزر + دالة التوجيه + حقل `HasRequiredData` في الـ DTO)، ولكن **الرابط لا يعمل ولا يستجيب** حتى الآن ويحتاج إلى تشخيص.

2. **ظهور نموذج إدخال البيانات المطلوبة (PatientRequiredDataEntryView):**
   - تم إصلاح المنطق الخلفي، ولكن **لم يتم اختبار ظهور النموذج فعلياً** عند اشتراك مريض جديد أو مريض لديه بيانات ناقصة (بسبب انتهاء حد الاستخدام اليومي).

3. **نظام التذكيرات التعليمية (Educational Reminders Engine):**
   - **لم يتم اختبار عمله** بناءً على البيانات التي يدخلها المريض.
   - **لم يتم مراجعة منطقه البرمجي** للتأكد من اتساقه مع التدفق الجديد (كما طلبت في بداية الجلسة).

4. **سياسات المنصة (Consent):**
   - تم استخدام نصوص ثابتة مؤقتاً (كما اتفقنا).
   - **مؤجل لجلسة قادمة:** إنشاء جدول `PlatformPolicies` موحد لإدارة سياسات (PSP, B2B, النقاط، إلخ) مع واجهة إدارة للمنصة.

---

#### 📌 المهام المؤجلة (لجلسة قادمة):
- **المرحلة ب:** فصل الاشتراك عن التحقق (إنشاء endpoints جديدة `preview` و `confirm` في الـ API) لضمان تطبيق الـ Consent قبل إتمام الاشتراك.
- **إعادة هيكلة `PspController.PatientDetails`:** فصله إلى UseCase (حالياً 250 سطراً في الـ Controller، وهو يخالف مبادئ Clean Architecture).
- **إعادة هيكلة `PatientMedicationService`:** الكود ضخم جداً ويحتاج إلى فصل (SRP).
- **تحسين إدارة CSS:** توزيع ملفات التنسيق في مجلدات منفصلة لكل مكون (تم الاتفاق عليها في الرد الأخير).

---

## صفحة دليل الأدوية تفتح بدون أدوية
وتم تسجيل اللوج الذي يظهر

```log
📐 [SafeArea] WebView padding: top=0.0dp, bottom=48.0dp
🔑 DefaultHeader set: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ...
📤 Request Body: {"invitationCode":""}
📡 POST: http://192.168.1.30:5235/api/psp/entry
🔑 DefaultHeader set: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ...
📤 Request Body: {"invitationCode":""}
📡 POST: http://192.168.1.30:5235/api/psp/entry
🔵 [GetUserActivePrograms] START for userId: 24
Microsoft.AspNetCore.Components.WebView.Maui.BlazorWebViewHandler: Debug: Intercepting request for https://0.0.0.1/_content/
🔵 [GetUserActivePrograms] START for userId: 24
Microsoft.AspNetCore.Components.WebView.Maui.BlazorWebViewHandler: Debug: Intercepting request for https://0.0.0.1/_content/
🔵 [GetUserActivePrograms] Found 3 patients
🔵 [GetUserActivePrograms] Patient ID: 17, ParticipationID: 3
✅ [GetUserActivePrograms] Latest dispensation: Token=RC-20261130-4467, ERxID=17
✅ [GetUserActivePrograms] Added program: Infertility Support Program
🔵 [GetUserActivePrograms] Patient ID: 1105, ParticipationID: 1023
✅ [GetUserActivePrograms] Latest dispensation: Token=RC-20261009-3782, ERxID=1090
✅ [GetUserActivePrograms] Added program: Infertility Support Program
🔵 [GetUserActivePrograms] Patient ID: 1105, ParticipationID: 1023
🔑 Token attached: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ...
📡 GET: http://192.168.1.30:5235/api/patient/medications/details/17
🔑 DefaultHeader set: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ...
📤 Request Body: {"invitationCode":""}
📡 POST: http://192.168.1.30:5235/api/psp/entry
🔵 [GetUserActivePrograms] START for userId: 24
✅ [GetUserActivePrograms] Latest dispensation: Token=RC-20261009-3782, ERxID=1090
✅ [GetUserActivePrograms] Added program: pregnant case support
🔵 [GetUserActivePrograms] Patient ID: 1126, ParticipationID: 1029
ℹ️ [GetUserActivePrograms] No active ERx for patient 1126 — continuing with empty ERx
ℹ️ [GetUserActivePrograms] No dispensations for patient 1126
✅ [GetUserActivePrograms] Added program: pregnant case support
🔵 [GetUserActivePrograms] Patient ID: 1126, ParticipationID: 1029
ℹ️ [GetUserActivePrograms] No active ERx for patient 1126 — continuing with empty ERx
ℹ️ [GetUserActivePrograms] No dispensations for patient 1126
✅ [GetUserActivePrograms] Added program: برنامج دعم مرضى السكر
🔵 [GetUserActivePrograms] Returning 3 programs
📦 Response Status: OK
📦 Deserialized: 0 items
📦 POST Response (200 OK): {"status":"ACTIVE_PROGRAMS","message":"لديك 3 برامج نشطة","activePrograms":[{"programId":2,"programName":"Infertility Support Program","tokenCode":"RC-20261130-4467","tokenExpiryDate":"2026-12-30T17:13:38.4896902","patientId":17,"userProfileId":24,"participationId":3,"eRxId":17,"eRxIds":[17],"isTrea
🔵 PspUiService: Got 3 programs
   ProgramId=2, PatientId=17, ParticipationId=3
   ProgramId=1, PatientId=1105, ParticipationId=1023
   ProgramId=4, PatientId=1126, ParticipationId=1029
🔵 [GetUserActivePrograms] Found 3 patients
🔵 [GetUserActivePrograms] Patient ID: 17, ParticipationID: 3
✅ [GetUserActivePrograms] Added program: برنامج دعم مرضى السكر
🔵 [GetUserActivePrograms] Returning 3 programs
📦 POST Response (200 OK): {"status":"ACTIVE_PROGRAMS","message":"لديك 3 برامج نشطة","activePrograms":[{"programId":2,"programName":"Infertility Support Program","tokenCode":"RC-20261130-4467","tokenExpiryDate":"2026-12-30T17:13:38.4896902","patientId":17,"userProfileId":24,"participationId":3,"eRxId":17,"eRxIds":[17],"isTrea
🔵 PspUiService: Got 3 programs
   ProgramId=2, PatientId=17, ParticipationId=3
   ProgramId=1, PatientId=1105, ParticipationId=1023
   ProgramId=4, PatientId=1126, ParticipationId=1029
✅ [GetUserActivePrograms] Latest dispensation: Token=RC-20261130-4467, ERxID=17
✅ [GetUserActivePrograms] Added program: Infertility Support Program
🔵 [GetUserActivePrograms] Patient ID: 1105, ParticipationID: 1023
✅ [GetUserActivePrograms] Latest dispensation: Token=RC-20261009-3782, ERxID=1090
11-30 23:45:33.740 I/VRI[MainActivity]@526b438( 3437): call setFrameRateCategory for touch hint category=no preference, reason=boost timeout, vri=VRI[MainActivity]@526b438
✅ [GetUserActivePrograms] Added program: pregnant case support
🔵 [GetUserActivePrograms] Patient ID: 1126, ParticipationID: 1029
ℹ️ [GetUserActivePrograms] No active ERx for patient 1126 — continuing with empty ERx
ℹ️ [GetUserActivePrograms] No dispensations for patient 1126
✅ [GetUserActivePrograms] Added program: برنامج دعم مرضى السكر
🔵 [GetUserActivePrograms] Returning 3 programs
📦 POST Response (200 OK): {"status":"ACTIVE_PROGRAMS","message":"لديك 3 برامج نشطة","activePrograms":[{"programId":2,"programName":"Infertility Support Program","tokenCode":"RC-20261130-4467","tokenExpiryDate":"2026-12-30T17:13:38.4896902","patientId":17,"userProfileId":24,"participationId":3,"eRxId":17,"eRxIds":[17],"isTrea
🔵 PspUiService: Got 3 programs
   ProgramId=2, PatientId=17, ParticipationId=3
   ProgramId=1, PatientId=1105, ParticipationId=1023
   ProgramId=4, PatientId=1126, ParticipationId=1029
```
---
[#1]


### 🔴 تشخيص عطل دليل الأدوية (من اللوج):

اللوج يوضح طلب الـ API التالي:
`📡 GET: http://192.168.1.30:5235/api/patient/medications/details/17`
وكانت النتيجة:
`📦 Deserialized: 0 items`

**التحليل:**
1. `17` هو `CaseID` الصحيح.
2. الـ API استجاب بنجاح (200 OK) ولكنه أرجع **قائمة فارغة (0 عناصر)**.
3. بما أنك أكدت أن البيانات موجودة في قاعدة البيانات (لدينا `PSPeRX` بحالة `ACTIVE` و `PSPeRXItems`)، فإن المشكلة تكمن في **فلترة الـ API** (`GetMedicationDetailsAsync`) أو في **طريقة تمرير الـ `CaseID`**.

**أين الخلل المحتمل؟**
في `GetMedicationDetailsAsync`، الشرط هو:
```csharp
.Where(e => e.CaseID == caseId && e.Status == "ACTIVE")
```
إذا كان `CaseID` الذي يصل إلى الـ API ليس `17` (مثلاً تم إرساله كـ string أو nullable ولم يتم تحويله بشكل صحيح)، أو إذا كانت الوصفة (ERx) الخاصة بالمريض 17 قد تغيرت حالتها في قاعدة البيانات، فلن تُرجع أي نتائج.

**الإصلاح المقترح (بدون تجربة بسبب انتهاء الحصة):**
تأكد من أن القيمة المُمررة في `MedicineGuidePage.razor` هي `CaseID` وليست `UserProfileID`. في `PspDetailComponent`، أنت تمرر `PatientId` (وهو `17`). لكن تأكد من أن `MedicineGuidePage` يستقبلها كـ `CaseIdOverride` ويستخدمها بشكل صحيح دون أن يطغى عليها `PatientSession.CurrentProgramId` أو أي قيمة أخرى.

### 📝 توثيق ما لم يكتمل (لجلسة قادمة):


1.  **زر "مراجعة بياناتي"** في تفاصيل البرنامج: لا يزال لا يعمل ولا يستجيب.
2.  **نموذج إدخال البيانات المطلوبة (`PatientRequiredDataEntryView`)**: لم يتم اختباره فعليًا عند اشتراك مريض جديد أو مريض ينقصه بيانات.
3.  **نظام التذكيرات التعليمية**: لم يتم اختبار عمله بناءً على البيانات التي يدخلها المريض، ولم يتم مراجعة منطقه البرمجي للتأكد من اتساقه.
4.  **دليل الأدوية**: لا يزال يعرض "لا توجد أدوية" رغم وجود البيانات (تم تشخيصه أعلاه).
5.  **إعادة هيكلة `PspController.PatientDetails`**: لم يتم فصله إلى UseCase (مخالف لمبادئ Clean Architecture).
6.  **إعادة هيكلة `PatientMedicationService`**: لم يتم فصله (مخالف لمبادئ SRP).
7.  **فصل الاشتراك عن التحقق (Backend)**: إنشاء endpoints جديدة `preview` و `confirm` لتطبيق الـ Consent قبل إتمام الاشتراك.
8.  **جدول سياسات المنصة (`PlatformPolicies`)**: إنشاء جدول ديناميكي وإدارة سياسات المنصة (PSP, B2B, النقاط) بدلاً من النصوص الثابتة.
9.  **تنظيم الروابط المجدولة**: فلترتها وربطها بالتذكيرات (كما طلبت في بداية الجلسة).

