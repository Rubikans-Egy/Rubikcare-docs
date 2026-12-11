# التوثيق الشامل لآخر 3 جلسات 

## 📌 أولاً: ملخص الجلسة الأولى  (Session Summary)

**الهدف:** دعم تعدد الأدوية والمراحل في برامج الدعم (PSP)، وبناء واجهة `CaseManagement` للطبيب (eRX)، وتعديل منطق الصرف ليدعم `Partial Dispense` والنقاط.

---

## ✅ ثانياً: ما تم إنجازه (Completed & Tested)

### 1. قاعدة البيانات (Database & Schema)
- **حذف البيانات التجريبية القديمة:** تم مسح `PatientMedicationSchedules`، `PSPDispensations`، `PSPeRXItems`، `PSPeRX`، و `PSPProgramPointTransactions` (المرتبطة بالصرف).
- **إضافة جدول `PSPDispensationItems`:** لدعم صرف دواء واحد أو أكثر في التوكن.
- **تعديل الكيانات (Migrations):**
  - إضافة `IsActive` و `ClinicID` و `PrescriptionID` إلى `PSPeRX`.
  - إضافة `IsActive` و `RefillIntervalDays` إلى `PSPeRXItem`.
  - تحويل `ERxID` في `PSPDispensation` و `ERxItemID` في `PSPDispensationItem` إلى **Nullable** (`int?`) لدعم الحالة التي لا يوجد فيها وصفة (`PSPeRX`).
- **إضافة نشاطين جديدين للنقاط:** `DISPENSATION_ITEM_COMPLETED = 12` و `DISPENSATION_ITEM_REFILL_COMPLETED = 13` (تم إضافتهما عبر Seed Script `V007`).
- **تعديل `PointActivityTypeIds.cs`:** إضافة الثوابت الجديدة.

### 2. منطق الصرف (Dispensation Logic)
- **`GenerateDispensationTokenHandler`:** تم إعادة كتابته بالكامل ليدعم حالتين:
  1. وجود `PSPeRX` (وصفة طبية) → يقرأ الأدوية من `PSPeRXItems`.
  2. عدم وجود `PSPeRX` (مريض عبر QR فقط) → يقرأ الأدوية من `PhaseMedication` مباشرة.
  - **الميزة:** يحدد الأدوية المستحقة بناءً على `RefillIntervalDays` لكل دواء.
- **`DispenseController`:**
  - `ConfirmDispense`: تم إعادة كتابته لدعم `Partial Dispense` (عبر `DispensationItemIDs`). يحسب الأسعار لكل دواء على حدة، ويحدث حالة `PSPDispensation` إلى `PARTIALLY_DISPENSED` أو `FULLY_DISPENSED`. يمنح النقاط لكل `Item` على حدة.
  - `ValidateToken`: أصبح يعرض قائمة `Items` (متعددة الأدوية) بدلاً من دواء واحد.
  - `ScanAndDispense`: تم توحيد منطقه مع `ConfirmDispense` (يستدعي `ProcessDispensationAsync`).
  - `GetMyPspOrders`: تم تعديله لدعم الحالات الجديدة `PARTIALLY_DISPENSED` و `FULLY_DISPENSED`.
- **نظام النقاط:** تم دعم منح النقاط لكل `DispensationItem` عند صرفه (Idempotency مضاف).

### 3. واجهة العيادة (Clinic UI - eRX)
- **`PrescriptionController` (Endpoints جديدة):**
  - `GET /api/clinic/prescriptions/patient/{caseId}/programs`: جلب برامج المريض.
  - `GET /api/clinic/prescriptions/patient/{caseId}/dispensation-plan?programId=`: جلب خطة الصرف (المرحلة النشطة + الأدوية).
  - `GET /api/clinic/prescriptions/available-medications?clinicId=`: جلب الأدوية غير المدعومة.
- **`CreatePrescriptionAsync`:** أصبح يستقبل `SupportedItems` (من الخطة) و `UnsupportedItems` (أدوية عادية)، ويُنشئ `PSPeRX` + `PSPeRXItems` بشكل آمن (داخل Transaction).
- **`CaseManagementPage` (مكونات Blazor):**
  - `CaseManagementPage.razor`: الحاوية الرئيسية (4 Tabs).
  - `PatientProfileTab`: يعرض بيانات المريض الأساسية (يحتاج إصلاح للجنس وتاريخ الميلاد).
  - `WritePrescriptionTab`: يعرض خطة الصرف (Read-Only) ويسمح باختيار الأدوية المدعومة + البحث عن أدوية غير مدعومة (تم إصلاح مشكلة زر البحث).
  - `DispensationPlanTab`: عرض خطة الصرف (يحتاج إصلاح لأن التبويب لا يفتح).
  - `PrescriptionHistoryTab`: سجل الوصفات السابقة.
- **إضافة زر "إدارة الحالة" في `ClinicPatientDetails`:** (تم تعديل الزر ليكون متناسقاً باستخدام `cpd-action-btn`). **تم حل مشكلة الترجمة** بإضافة `cmTrans` إلى `LoadTranslations`.
- **PWA & MAUI:** تم إنشاء `CaseManagementFlow.xaml` (MAUI) و `CaseManagement.razor` (PWA)، وربط `ClinicPatientDetailsNavigationBridge.GoToCaseManagement`.

---

## 🔴 ثالثاً: المشاكل التقنية المتبقية (Technical Debt & Issues)

### أ. في واجهة العيادة (`CaseManagement`)
1. **تبويب "خطة الصرف" (`DispensationPlanTab`) لا يفتح:** يظهر فارغاً. يحتاج إلى جلب قائمة البرامج (Programs) أولاً ثم عرض الخطة، أو تمرير `ProgramId` بشكل صحيح.
2. **النصوص الباهتة (Opacity):** في `WritePrescriptionTab` (الأدوية المختارة) و `PrescriptionHistoryTab` (سجل الوصفات)، النصوص شبه شفافة. **السبب:** طبقة `cm-loading-overlay` في `CaseManagementPage` لا تختفي (لأن `_isLoading` لا يصبح `false`)، أو أن هناك مشكلة في `z-index`.
3. **بيانات المريض الأساسية فارغة:** (الجنس، تاريخ الميلاد) في `PatientProfileTab`. لأن `UserProfile` لا يحتوي عليها في بيانات المريض الحالي.
4. **تنسيقات `CreatePrescriptionAsync`:** الأدوية التي تم اختيارها في `WritePrescriptionTab` تبدو باهتة (تحتاج تغميق لون الخلفية).

### ب. ديون تقنية (Technical Debt) متراكمة (تم رصدها أثناء الجلسة)
1. **`PrescriptionService` في `Application`:** تم نقله إلى `Infrastructure`، لكنه يحتاج إعادة هيكلة (SRP) لأنه ضخم جداً.
2. **`DispenseController`:** 1500+ سطر. يحتاج إلى استخراج Handlers (`ConfirmDispensationHandler`, `ValidateTokenHandler`, `ApplyPointsHandler`). 
3. **`PspController.PatientDetails`:** 250+ سطر (يخالف Clean Architecture). يحتاج إلى UseCase.
4. **`T()` في `MAUI`:** هناك مشكلة في ظهور مفاتيح الترجمة في MAUI (موثقة في `04-TRANSLATION`).
5. **`GetLastRefillNumber`:** يعتمد على `ERx.CaseID` (يحتاج اختباراً عند عدم وجود ERx).

---

## ⏭️ رابعاً: خطة العمل للجلسة القادمة (Next Steps)

### 1. إصلاح المشاكل المتبقية (Immediate Fixes)
- **`DispensationPlanTab`:** إضافة قائمة منسدلة لاختيار البرنامج، ثم عرض الخطة الخاصة به.
- **طبقة التحميل (Overlay):** إزالة `cm-loading-overlay` من `CaseManagementPage` (أو إصلاح `_isLoading`).
- **`PatientProfileTab`:** عرض "غير محدد" بدلاً من الحقول الفارغة.

### 2. جانب المريض: توليد توكن الصرف (Patient Token Generation)
- **الواجهة (`PspDetailComponent.razor`):** 
  - تحتاج إلى تعديل لتستدعي `GenerateDispensationTokenHandler` الجديد.
  - يجب عرض `Items` (الأدوية التي تم توليد التوكن لها) في صفحة تفاصيل البرنامج.
  - إصلاح زر "توليد توكن" (يستخدم الآن `api/dispense/generate-next-token`).
- **تحديث `PatientProgramDetailsResponse`:** ليعرض `Items` الخاصة بالتوكن الحالي.

### 3. جانب الصيدلي: صرف الأدوية (Pharmacist Dispense UI)
- **تعديل `TokenRedemptionCard.razor` (أو `PharmacyOrderDetailsComponent.razor`):**
  - عرض قائمة `ValidateTokenResponse.Items` (بأسماء الأدوية والكميات).
  - إضافة `Checkboxes` لكل دواء (لدعم Partial Dispense).
  - إرسال `DispensationItemIDs` المحددة إلى `ConfirmDispense`.
- **تحديث واجهة `PharmacyScanTokenPage`:** لعرض تفاصيل التوكن بشكل صحيح.

### 4. إعادة هيكلة (Refactoring - إن سمح الوقت)
- استخراج منطق `DispenseController` إلى Handlers.
- استخراج منطق `PspController` إلى UseCases.

---
# التوثيق الشامل للجلسة الثانية 

## 📌 أولاً: ملخص الجلسة (Session Summary)

**الهدف:** دعم تعدد الأدوية والمراحل في برامج الدعم (PSP)، وبناء واجهة `CaseManagement` للطبيب (eRX)، وتعديل منطق الصرف ليدعم Partial Dispense والنقاط، وإعادة هيكلة `DispenseController`، وإضافة تبويبات (Tabs) لواجهة المريض `PspDetailComponent` مع تبويب جديد للوصفات الطبية (eRX) والوصول إلى ملفات طبية أخرى.

---

## ✅ ثانياً: ما تم إنجازه (Completed & Tested)

### 1. إعادة هيكلة `DispenseController` (Clean Architecture)
تم استخراج المنطق المعقد من `DispenseController.cs` (الذي كان يتجاوز 1900 سطر) إلى Handlers في طبقة `Infrastructure`، وتم تسجيلها في `InfrastructureExtensions.cs`. الملف أصبح أنظف وأخف بكثير، وتم حذف الكود الميت. الـ Handlers المنشأة:
- `ConfirmDispensationHandler`
- `ApplyPointsToTokenHandler`
- `ValidateTokenHandler`
- `GetMyPspOrdersHandler`

### 2. إصلاح مشاكل الترجمة والـ CSS
- تم إنشاء سكربت SQL (باستخدام `MERGE` و `N''`) لإضافة ترجمات التبويبات الجديدة (`SHARED.PSP_DETAIL.TAB_OVERVIEW`، `TAB_PLAN`، `TAB_HISTORY`، و `PSP.PRESCRIPTIONS.TITLE`). 
- تم حل مشكلة `Module` الخاطئ في الترجمات (تغييرها إلى `PSP.PRESCRIPTIONS`).
- تم إصلاح تنسيقات CSS في `WritePrescriptionTab` (إزالة الشفافية وجعل النصوص داكنة وواضحة).

### 3. الواجهات (Frontend)
- تم إنشاء مكونات تبويبات جديدة للمريض: `PspOverviewTab`، `PspPlanTab`، `PspHistoryTab`، وتحديث `PatientPrescriptionTab` (مع إضافة أزرار المشاركة ورفع الملفات).
- تم إصلاح أخطاء البناء (`CS8917`, `RZ10009`, `CS0103`، `CS1593`, `RZ1010`) المتعلقة بتمرير الـ `Translate` والـ `@key`، والتأكد من أن كل مكون يحمّل ترجمته بنفسه (أو يستقبلها كـ Parameter).
- تم حذف النسخة المكررة من `PatientPrescriptionTab.razor` في المسار القديم.

### 4. التوثيق (Documentation)
- تمت مراجعة وثائق `05-PSP`، `01-ARCHITECTURE`، `02-IDENTITY`، `04-TRANSLATION`، `06-POINTS`، و `13-MAUI` بدقة، وتم توثيق مشاكل التنسيق (Formatting) التي تحتاج إلى إصلاح في الجلسات القادمة.

---

## 🔴 ثالثاً: المشكلة الحالية (Current Blocking Issue)

**السياق:** تم إعادة هيكلة `PspDetailComponent.razor` ليعرض 4 تبويبات (Overview, Plan, Prescriptions, History). تم التأكد من نجاح البناء (Build) في تطبيق MAUI، ولكن **المشكلة مستمرة في واجهة المستخدم (UI)**.

**الأعراض الدقيقة:**
1. **عنوان التبويب لا يظهر:** شريط التبويبات (Tabs Nav) يظهر على الشاشة (كمربعات فارغة أو خط رفيع)، ولكن النصوص (العناوين) لا تظهر مطلقاً، حتى عند استخدام النصوص المباشرة (Hardcoded) أو عند محاولة عرض المفاتيح الخام (Fallback).
2. **التبويبات لا تفتح:** عند الضغط على أي تبويب (حتى `Overview`)، لا يتم عرض المحتوى الخاص به، أو أن المحتوى يظهر فارغاً تماماً.
3. **المحتوى الأول فقط يعمل:** في بعض المحاولات، ظهر محتوى `Overview` فقط، ولكن بمجرد محاولة التبديل إلى تبويب آخر، تختفي كل البيانات.
4. **الفرق الجوهري:** صفحة الطبيب (`CaseManagementPage`) التي تستخدم نفس النمط (Tabs مع `BlazorWebView`) **تعمل بكفاءة تامة** بدون أي مشاكل، مما يؤكد أن بيئة MAUI و `BlazorWebView` في المشروع سليمة تماماً، وأن المشكلة تكمن تحديداً في طريقة بناء أو تمرير البيانات في `PspDetailComponent` أو مكوناته الفرعية.

**ما تم تجربته (ولم ينجح):**
- تمرير `Translate` كـ `Func<string, string>` من الأب إلى الأبناء.
- جعل كل مكون فرعي يحمّل ترجمته الخاصة باستخدام `@inject`.
- تمرير `Translations` كـ `Dictionary` من الأب إلى الأبناء (نمط Dumb Components).
- إزالة `@key` تماماً.
- إضافة `StateHasChanged` في `SetTab`.
- إجبار الـ CSS على الظهور باستخدام `style="display: flex !important; ..."`.

---

## ⏭️ رابعاً: خطة العمل للجلسة القادمة (Next Steps)

### 1. حل مشكلة تبويبات `PspDetailComponent` (أولوية قصوى)
- **مراجعة النمط المستخدم في `CaseManagementPage` حرفياً** ومقارنته بـ `PspDetailComponent` لاكتشاف الفرق الجوهري (مثلاً: طريقة استدعاء المكونات الفرعية، أو طريقة تمرير الـ `ApiService`، أو استخدام `@key`، أو الـ `RenderMode`، أو بنية الـ HTML).
- **عزل المشكلة:** إنشاء مكون اختباري بسيط في `PspDetailComponent` (مثلاً `<div>Test</div>`) لمعرفة ما إذا كان الـ `BlazorWebView` يعرضه أم لا، ثم بناء التبويبات تدريجياً.

### 2. استكمال المرحلة 3: مشاركة الوصفة مع الصيدلية (بعد حل مشكلة الواجهة)
- ربط زر "مشاركة" في `PatientPrescriptionTab` بـ Endpoint جديد في الـ Backend.
- فحص نظام الطلبيات (`SendToPharmacy`, `SubmitForApproval`) وتعديل ما يلزم لتمكين المريض من مشاركة الوصفة مع صيدلية معينة.

### 3. التوسعات المستقبلية (توثيق فقط)
- إنشاء سجل طبي كامل للمريض (ملفات، تحاليل، وصفات، أدوية مفضلة).
- إنشاء صفحة تفضيلات المريض (`PatientPreferencesPage`).
- تمكين المريض من رفع ملفات أخرى بخلاف التحاليل (تقارير طبية، أشعة).
- قائمة الأدوية المفضلة ومقدمي الخدمة المفضلين.
- ميزة مشاركة التطبيق مع العيادات/الصيدليات التي ليس لديها تطبيق.

---
إليك ملخص شامل للجلسة الحالية، مع توضيح الملفات التي عملنا عليها، والمشكلة الحالية، والخطوات المتبقية.

---

## 📋 ملخص الجلسة الثالثة 

### 🎯 الهدف العام للجلسة
إكمال واجهة المريض (`PspDetailComponent`) بأربعة تبويبات (نظرة عامة، خطة الصرف، السجل الطبي، المحتوى والإرشادات)، وربطها بخطة الصرف والوصفات الطبية والتحاليل، تمهيداً لإكمال الحلقة التكرارية (من الطبيب → المريض → الصيدلية).

---

### ✅ ما تم إنجازه في هذه الجلسة

#### 1. إعادة هيكلة التبويبات (Tabs)
- تم الاتفاق على 4 تبويبات:
  - **Overview** (نظرة عامة): نبذة عن البرنامج + كارت الصرف + النقاط + الإحصائيات.
  - **Plan** (خطة الصرف): مراحل خطة الصرف والجرعات.
  - **Records** (السجل الطبي): الوصفات الطبية + التحاليل + دليل الأدوية.
  - **Resources** (المحتوى والإرشادات): الروابط العلمية + زر مراجعة البيانات.
- تم تعديل `PspDetailComponent.razor` ليعرض هذه التبويبات مع `@onclick` و `@key` و `ErrorBoundary`.

#### 2. إصلاح أخطاء البناء (Build Errors)
- تم حل مشكلة `CS1012` (علامات الاقتباس المفردة) باستخدام `@(() => SetTab("..."))`.
- تم حل مشكلة `CS7036` (الباراميتر `tab` المفقود).
- تم حل مشكلة `CS0103` (المتغير `_dispensationTokenService` المفقود) في `DispenseController.cs`.

#### 3. إصلاح خطة الصرف (`PspPlanTab`)
- تم اكتشاف أن الـ Endpoint الصحيح هو `api/dispensationplans/program/{programId}`، ثم جلب المراحل عبر `api/psp/plans/{planId}/phases`.
- تم تعديل `PspPlanTab.razor` ليعرض المراحل والأدوية.

#### 4. تعديلات على المكونات الفرعية
- **`PspOverviewTab`**: تم تنظيفه من الروابط والتحاليل (نقلها للتبويبات الأخرى).
- **`PspHistoryTab`**: تم تحويله ليعرض الروابط وزر مراجعة البيانات.
- **`PatientPrescriptionTab`**: تم إضافة الأكورديون (Accordion) وأزرار "طلب صرف من صيدلية" و"مشاركة مع عيادة"، وأزرار التحاليل ودليل الأدوية.

#### 5. إصلاحات CSS
- تم إعادة ملف `psp-detail.css` إلى نسخته الأصلية (بدون تعديلاتي التي أفسدت التنسيق).
- تم التأكيد على أن صفحة دليل الأدوية تعتمد على `MedicationSchedulePage.css` (كلاسات `sp-*`).

#### 6. تعديل الـ Backend
- **`DispenseController.cs`**: تم إضافة `IDispensationTokenService` وحقنه في الـ Constructor.
- **`DispensationPlansController.cs`**: تم التأكيد على وجود الـ Endpoint `program/{programId}`.

#### 7. تشخيص مشكلة الترجمة
- تم التأكد من أن `LoadTranslations` تعمل وتجلب المفاتيح (1486 مفتاح).
- تم التأكد من أن المفاتيح موجودة في قاعدة البيانات (`SHARED.PSP_DETAIL.TAB_RECORDS` و `TAB_RESOURCES`).
- **لكن** المشكلة لا تزال قائمة: عناوين التبويبات لا تظهر.

---

### 📂 الملفات التي عملنا عليها

#### Backend (API)
| الملف | التعديل |
|-------|---------|
| `RubikCare.Api.Web/Controllers/Pharmacy/DispenseController.cs` | إضافة `IDispensationTokenService` + حقنه |
| `RubikCare.Application/Services/PSP/DispensationTokenService.cs` | (لم نعدله، لكنه مرتبط) |
| `RubikCare.Api.Web/Controllers/PSP/DispensationPlansController.cs` | (لم نعدله، لكنه يحتوي على الـ Endpoint الصحيح) |
| `RubikCare.Api.Web/Controllers/PSP/PspController.DispensationPlans.cs` | (لم نعدله، لكنه يحتوي على `plans/{planId}/phases`) |

#### Frontend (Shared.UI)
| الملف | التعديل |
|-------|---------|
| `PspDetailComponent.razor` | إعادة هيكلة التبويبات + `ErrorBoundary` + `@onclick` |
| `PspOverviewTab.razor` | تنظيفه من الروابط والتحاليل |
| `PspPlanTab.razor` | تعديل لجلب خطة البرنامج + عرض المراحل |
| `PatientPrescriptionTab.razor` | إضافة أكورديون + أزرار المشاركة والطلب + أزرار التحاليل |
| `PspHistoryTab.razor` | تحويله لعرض الروابط وزر مراجعة البيانات |
| `psp-detail.css` | إعادة إلى النسخة الأصلية (بدون تعديلات) |
| `MedicineGuidePage.css` | (لم نعدله، لكنه مرتبط) |
| `MedicationSchedulePage.css` | (لم نعدله، لكنه مرتبط) |

---

### 🚨 المشكلة الحالية

#### المشكلة الأساسية: عناوين التبويبات لا تظهر (شريط أزرق فارغ بدون نصوص أو أيقونات)

**الأعراض:**
- شريط التبويبات يظهر كأزرار فارغة (بدون نصوص أو أيقونات).
- باقي الصفحة (Overview، Plan، Prescriptions) تعمل وتظهر النصوص بشكل صحيح.
- النصوص داخل بطاقات دليل الأدوية والتحاليل (في تبويب Records) لا تظهر، ولكن الأيقونات تظهر.

**ما تم التأكد منه:**
- `_translations` تحتوي على 1486 مفتاح (بما فيها `TAB_OVERVIEW`).
- المفاتيح موجودة في قاعدة البيانات (`SHARED.PSP_DETAIL.TAB_OVERVIEW`، إلخ).
- `T()` في `PspDetailComponent` تجد المفاتيح (بسبب `TAB_OVERVIEW = 'نظرة عامة'` في الـ Log).
- `PspOverviewTab` و `PspPlanTab` تعملان وتظهر النصوص.

**ما لم يتم التأكد منه بعد:**
- هل الأيقونات (🏠، 📋) موجودة في الـ DOM؟
- هل `_activeTab` له قيمة افتراضية صحيحة؟
- هل هناك `@if` خارجي يمنع رسم محتوى الأزرار؟
- هل `@onclick` يعمل فعلياً (عند الضغط على التبويب)؟

**الاحتمالات:**
1. **مشكلة في CSS**: قد يكون هناك `display: none` أو `visibility: hidden` على `span` داخل الأزرار (لكننا حذفنا كل CSS الخاص بالتبويبات).
2. **مشكلة في HTML**: قد يكون هناك خطأ في بنية الأزرار (مثلاً `<span>` غير مغلق).
3. **مشكلة في Blazor (RenderTree)**: قد يكون هناك خطأ يمنع رسم محتوى الأزرار.
4. **مشكلة في `_isTranslationsLoaded`**: قد لا يكون `true` عند رسم التبويبات.

---

### 📋 ما تبقى من خطوات لإنهاء المهمة

#### 1. حل مشكلة عناوين التبويبات (أولوية قصوى)
- **الخطوة 1**: أضف `Console.WriteLine` في `PspDetailComponent` لطباعة `_translations.Count`، `_activeTab`، و `_program != null` قبل وبعد `StateHasChanged`.
- **الخطوة 2**: استخدم `ErrorBoundary` لكشف أي خطأ.
- **الخطوة 3**: جرب استبدال `@T(...)` بنص ثابت (مثلاً "نظرة عامة") لمعرفة ما إذا كانت المشكلة في `T()` أو في HTML/CSS.
- **الخطوة 4**: افحص الـ DOM (Remote Debugging) لمعرفة ما إذا كانت `<span>` موجودة أم لا.

#### 2. حل مشكلة نصوص بطاقات دليل الأدوية والتحاليل
- **السبب**: `PatientPrescriptionTab` لا يستقبل `Translations` من `PspDetailComponent`.
- **الحل**: أضف `Translations="_translations"` إلى استدعاء `PatientPrescriptionTab` في `PspDetailComponent`، وأضف `[Parameter] public Dictionary<string, string> Translations { get; set; }` في `PatientPrescriptionTab`.

#### 3. إكمال ربط "طلب صرف من صيدلية"
- **الحالي**: الزر يوجه إلى `/pharmacy-search?prescriptionCode=...` (للويب).
- **المطلوب**: في MAUI، استخدم `PspDetailNavigationBridge` لتمرير `PrescriptionCode` إلى صفحة البحث عن صيدلية.
- **الـ Backend**: يحتاج إلى Endpoint جديد لجلب أدوية الوصفة، وتعديل `PatientRetailCheckoutController` ليقبل `PrescriptionId` بدلاً من `CartItems`.

#### 4. إكمال ربط "مشاركة مع عيادة"
- **الحالي**: الزر يشارك `PrescriptionCode` عبر `navigator.share` أو النسخ.
- **المطلوب**: توليد رابط عام (Public Link) صالح لمدة 24 ساعة، يمكن للمريض مشاركته مع العيادة.
- **الـ Backend**: يحتاج إلى Endpoint جديد لتوليد رابط المشاركة.

#### 5. إكمال الحلقة التكرارية مع الصيدلي
- **الواجهة**: تعديل واجهة الصيدلي لعرض الطلبات وتحديث حالتها (CONFIRMED, PREPARING, SHIPPED).
- **الـ Backend**: الـ API موجود بالفعل (`PUT /api/patient/orders/{id}/status`)، ولكن يحتاج إلى ربط الواجهة به.

#### 6. إضافة مفاتيح الترجمة الناقصة
- `SHARED.PSP_DETAIL.TAB_RECORDS` (موجود في قاعدة البيانات).
- `SHARED.PSP_DETAIL.TAB_RESOURCES` (موجود في قاعدة البيانات).
- تأكد من أن `LocalizationService` يُرجعها (مسح الـ Cache).

---

### 📌 ملاحظات هامة
- **صفحة دليل الأدوية** تعتمد على `MedicationSchedulePage.css` (كلاسات `sp-*`).
- **صفحة الوصفات الطبية** تعتمد على `psp-detail.css` (كلاسات `pp-*`).
- **التبويبات** تعتمد على `psp-detail.css` (كلاسات `psp-tab-*`).

---

**الخلاصة:** المهمة الحالية هي حل مشكلة عدم ظهور عناوين التبويبات. بعد ذلك، سننتقل إلى ربط زر "طلب صرف من صيدلية" بواجهة الصيدلي، ثم إكمال الحلقة التكرارية.

## 📝 خامساً: ملاحظات هامة
- تم التأكيد على أن ترجمة المفاتيح الجديدة تعمل بشكل ممتاز في باقي صفحات النظام.
- تم التأكيد على أن صفحة الطبيب (`CaseManagementPage`) تعمل بكفاءة تامة (بما فيها التبويبات).
- تم التأكيد على أن نظام النقاط مخصص حصراً لبرامج الدعم (PSP) ولا يجب أن يشمل الأدوية غير المدعومة.
