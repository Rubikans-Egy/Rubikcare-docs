# التوثيق الشامل لآخر جلستين 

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

## 📝 خامساً: ملاحظات هامة
- تم التأكيد على أن ترجمة المفاتيح الجديدة تعمل بشكل ممتاز في باقي صفحات النظام.
- تم التأكيد على أن صفحة الطبيب (`CaseManagementPage`) تعمل بكفاءة تامة (بما فيها التبويبات).
- تم التأكيد على أن نظام النقاط مخصص حصراً لبرامج الدعم (PSP) ولا يجب أن يشمل الأدوية غير المدعومة.
