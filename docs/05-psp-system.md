
# 05 — PSP (نظام برامج دعم المرضى)

**الإصدار:** 3.1 (Unified Edition)
**آخر تحديث:** 16 ديسمبر 2026
**الحالة:** ✅ مرجع شامل — يدمج 07 + User Flow + الكود الفعلي
**الجمهور:** فريق التطوير + AI Assistants

---

## 📌 الجزء صفر: نظرة عامة

### 0.1 ما هو نظام PSP؟

**PSP** = **Patient Support Programs** = **برامج دعم المرضى**.

**الهدف:** تقديم دعم (مالي، طبي، تعليمي) للمرضى من خلال شركات الأدوية، مع تتبع كامل للرحلة العلاجية.

### 0.2 المكونات الأساسية

| # | المكوّن | الوصف |
|:-:|:---|:---|
| **1** | **Program** | البرنامج (علاج السكري، علاج الأنيميا...) |
| **2** | **ProgramMedication** | الأدوية المرتبطة بالبرنامج |
| **3** | **DispensationPlan** | خطة الصرف |
| **4** | **DispensationPlanPhase** | ⭐ مراحل خطة الصرف |
| **5** | **Dispensation** | عمليات الصرف الفعلية |
| **6** | **Patient** | المرضى المشاركين |
| **7** | **Invitation** | الدعوات |
| **8** | **Participation** | المشاركات |
| **9** | **eRX** | الروشتات الإلكترونية |
| **10** | **PSPRequiredTest** | التحاليل المطلوبة |
| **11** | **PSPTestResult** | نتائج التحاليل |

---

## 🗄️ الجزء الأول: هيكل الكيانات (Domain Entities)

### 1.1 المسار

```
RubikCare.Domain\Entities\PSP\
├── Config\          ← إعدادات
│   ├── PSPRequiredDataEntry.cs
│   ├── PSPRequiredFollowUp.cs
│   └── PSPRequiredTest.cs
│
├── Core\            ← القلب
│   ├── LinkTargetAudience.cs
│   ├── PSPDispensation.cs
│   ├── PSPDispensationPlan.cs
│   ├── PSPDispensationPlanMedication.cs
│   ├── PSPDispensationPlanPhase.cs               ⭐
│   ├── PSPDispensationPlanPhaseMedication.cs     ⭐
│   ├── PSPeRX.cs
│   ├── PSPInvitation.cs
│   ├── PSPParticipation.cs
│   ├── PSPPatient.cs
│   ├── PSPProgram.cs
│   ├── PSPProgramLink.cs
│   ├── PSPProgramMedication.cs
│   └── PSPProgramSpeciality.cs
│
├── Doctor\
│   └── DoctorNote.cs
│
├── Execution\
│   ├── PSPFollowUpRecord.cs
│   └── PSPTestResult.cs
│
└── Patient\
    └── PSPAdverseEvent.cs
```
### 1.1.1 الكيانات الجديدة (Multi-Medication & Partial Dispense)

| الكيان | الموقع | الدور |
|---|---|---|
| `PSPDispensationItem` | `Domain/Entities/PSP/Core/` | تفاصيل صرف دواء واحد داخل توكن. يحتوي: `DispensationItemID`, `DispensationID`, `ERxItemID` (nullable), `ProgramMedicationID`, `PlannedQuantity`, `QuantityDispensed`, `UnitPrice`, `TotalAmount`, `PatientPayment`, `PSPCoverage`, `Status` (PENDING/DISPENSED), `DispenseDate`, `PharmacyID`, `PharmacistID` |
| `PSPeRXItem` | `Domain/Entities/PSP/Core/` | تفاصيل دواء داخل وصفة الدعم. يحتوي: `ERxItemID`, `ERxID`, `ProgramMedicationID`, `Dosage`, `Frequency`, `Instructions`, `Quantity`, `RefillIntervalDays` (Snapshot من PhaseMedication), `IsOverridden`, `OverrideTimesPerDay`, `OverrideQuantityPerDispense`, `IsActive` |
| `ClinicProgramReferral` | `Domain/Entities/Clinic/` | كود إحالة ثابت للعيادة (ClinicID + ProgramID + ReferralCode). يُستخدم للاشتراك عبر QR الموحد |

### 1.2 خريطة العلاقات

```
PSPProgram (البرنامج)
    │
    ├── ProgramID ──┬──> PSPProgramMedications (أدوية البرنامج)
    │               │         │
    │               │         └── ProgramMedicationID ──┐
    │               │                                   │
    │               └──> PSPDispensationPlans (خطط الصرف)
    │                         │
    │                         └── PlanID ──┐
    │                                      │
    │                                      ▼
    │                          PSPDispensationPlanMedications
    │                          (Legacy — دواء في الخطة مباشرة)
    │
    └── ProgramID ──> PSPRequiredTests / PSPRequiredFollowUps / PSPRequiredDataEntries
```

### 1.3 ⭐ مع Phase System الجديد

```
PSPProgram
  └── PSPDispensationPlan
        ├── PSPDispensationPlanMedication (Legacy — للتوافق)
        └── PSPDispensationPlanPhase ⭐ جديد
              └── PSPDispensationPlanPhaseMedication ⭐ جديد
                    └── PSPProgramMedication
```

### 1.4 ⭐ إصلاح الجذور المعمارية: `PatientID` vs `CaseID` (جلسة #136)

#### 1.4.1 المشكلة الجذرية (Root Cause)

**قبل الإصلاح:**
- كان `PSPPatient` يُنشأ **جديداً** لكل مشاركة (Participation) في برنامج جديد.
- هذا أدى إلى وجود **عدة `PatientID` لنفس الشخص** (`UserProfileID`).
- مثال حقيقي: shadyelzaher@rubikcare.com كان لديه `PatientID = 18` (Infertility) و `PatientID = 1081` (pregnant case).
- **النتيجة:** فوضى في نظام النقاط (النقاط تذهب لـ `PatientID` عشوائي)، والتقارير، والمواعيد.

#### 1.4.2 الإصلاح الجذري (Root Fix)

**البنية الجديدة:**
UserProfile (شخص واحد)
└── PSPPatient (سجل واحد — CaseID)
├── PSPParticipation (البرنامج 1)
├── PSPParticipation (البرنامج 2)
└── PSPParticipation (البرنامج 3)

text

**التغييرات الرئيسية:**

| # | التغيير | الملف | التفاصيل |
|---|---------|-------|-----------|
| 1 | `PatientID` → `CaseID` | كل الكيانات (`PSPPatient`, `PSPeRX`, `PSPReminder`, `PSPTestResult`, `PSPFollowUpRecord`, `PSPAdverseEvent`, `DoctorNote`) | إعادة تسمية عبر Migration (RenameColumn) |
| 2 | Migration `RenamePatientIdToCaseId` | `RubikCare.Infrastructure/Migrations/` | RenameColumn + تحديث الـ FKs |
| 3 | `UNIQUE INDEX` على `PatientProfileID` | `PSPPatients` | منع تكرار المريض نهائياً |
| 4 | `PSPEnrollmentService` | `RubikCare.Application/Services/PSP/` | البحث عن `PSPPatient` بـ `PatientProfileID` (وليس إنشاء جديد) |
| 5 | `PspController.GetUserActivePrograms` | `Api.Web/Controllers/PSP/PspController.Helpers.cs` | إرجاع كل البرامج حتى لو لم يكن لها `eRx` أو `Dispensation` |
| 6 | `TryAwardDailyDosePointsAsync` | `PatientMedicationService.cs` | البحث عن `CaseID` الصحيح بناءً على `ProgramID` |

#### 1.4.3 القواعد الصارمة (Rules) — لا تكسرها أبداً

| # | القاعدة | السبب |
|---|---------|-------|
| **R1** | **لا تنشئ `PSPPatient` جديداً إذا كان `PatientProfileID` موجوداً.** | هذا هو أصل الفوضى. استخدم `Participations` للتعدد. |
| **R2** | **استخدم `PatientProfileID` (وليس `CaseID` أو `PatientID`) للبحث عن "الشخص".** | `CaseID` يمثل "حالة"، وليس "شخصاً". |
| **R3** | في PointsContext، الحقل `CaseID` يحمل قيمة `PatientProfileID` (وليس `CaseID` من `PSPPatient`). | هذا هو التصميم الحالي  06-POINTS §11.1.3. |
| **R4** | **`PSPPatient.ParticipationID` يشير إلى "أول مشاركة" فقط (موروث).** | لا تعتمد عليه للبحث عن "كل المشاركات". استخدم `PSPParticipations` مباشرة. |
| **R5** | **في `GetUserActivePrograms`، لا تتخطى البرنامج إذا لم يجد `eRx` أو `Dispensation`.** | البرنامج موجود حتى لو لم يُصرف بعد. |
| R6 | `PSPDispensationItem` هو وحدة الصرف الفعلية (وليس `PSPDispensation`). النقاط تُمنح لكل `DispensationItem` (ActivityTypeIDs 12, 13) — و `DISPENSATION_COMPLETED` (4) فقط عند `FULLY_DISPENSED`. | دعم الصرف الجزئي (Partial Dispense). |
| R7 | عند `PARTIALLY_DISPENSED` — `TokenUsed` يبقى `false` (لأن الأدوية المتبقية لم تُصرف). عند `FULLY_DISPENSED` — `TokenUsed = true`. | منع توليد توكن جديد قبل إكمال الصرف. |
| R8 | `ValidateTokenHandler` يتحقق من `ProgramId` (إذا تم تمريره) — إذا لم يطابق `eRx.ProgramID`، يُرجع `IsValid = false`. | منع الصرف من برنامج مختلف. |
| R9 | `ValidateTokenHandler` يُرجع `Items` (فقط `Status = "PENDING"`) — لعرض الأدوية المتبقية في واجهة الصيدلي. | دعم الصرف الجزئي. |
| R10 | عند الاشتراك عبر QR (`HandleClinicReferralEntry`)، إذا لم توجد `PSPeRX` — تُنشأ تلقائياً (`EnsureERxExistsForNewPatientAsync`) من `PSPProgramMedications`. | ضمان وجود وصفة لكل مشترك (لأن الصرف بدون وصفة ممنوع). |

#### 1.4.4 كيف يعمل نظام النقاط الآن (بعد الإصلاح)
تأكيد التناول (ScheduleID من البرنامج 1)
↓
UpdateScheduleStatusAsync
↓
TryAwardDailyDosePointsAsync
├── جلب PSPPatient (CaseID=1083, ProgramID=1)
├── بناء PointsContext (CaseID=15 [= PatientProfileID], OrganizationID=1267)
└── AwardByCampaignAsync(campaignId=1, ...)
↓
Scheme 1 (PSP.CUP)
↓
Rule (ActivityTypeID=8, Points=5)
↓
EarnPointsHandler
├── Balance(BeneficiaryID=15, SchemeID=1)
└── PSPProgramPointTransaction (Points=+5)



#### 1.4.5 سيناريوهات اختبار القبول (Acceptance Tests)

| # | السيناريو | النتيجة المتوقعة |
|---|-----------|-------------------|
| 1 | المريض مشترك في برنامجين | `PSPPatients` يحتوي سجلاً واحداً فقط (`CaseID` واحد) |
| 2 | فتح PspEntry | يظهر **كل** البرامج النشطة (حتى لو لم تُصرف) |
| 3 | تأكيد التناول في البرنامج 1 | النقاط تزيد في `Scheme 1` (وليس `Scheme 7`) |
| 4 | تأكيد التناول في البرنامج 2 | النقاط تزيد في `Scheme 7` (وليس `Scheme 1`) |
| 5 | صرف الدواء | النقاط تزيد بناءً على `ActivityTypeID` للصرف |
| 6 | استخدام النقاط (ApplyPoints) | `Balance` ينخفض، `PatientPayment` ينخفض |

#### 1.4.6 الملفات المتأثرة (للمراجعة المستقبلية)

| الطبقة | الملفات |
|--------|---------|
| **Domain** | `PSPPatient.cs`, `PSPeRX.cs`, `PSPReminder.cs`, `PSPTestResult.cs`, `PSPFollowUpRecord.cs`, `PSPAdverseEvent.cs`, `DoctorNote.cs`, `PointsContext.cs` |
| **Infrastructure** | `BusinessDbContext.cs` (ConfigurePSPModels), `EarnPointsHandler.cs` |
| **Application** | `PSPEnrollmentService.cs`, `PatientMedicationService.cs` |
| **API** | `PspController.Helpers.cs`, `PspController.patientdetails.cs`, `DispenseController.cs`, `PatientMedicationsController.cs` |
| **Migrations** | `20261021XXXXXX_RenamePatientIdToCaseId.cs` |
| **Shared.UI** | `PspDetailComponent.razor`, `MedicationSchedulePage.razor`, `PspEntry.razor` |


## 🎯 الجزء الثاني: نظام مراحل خطة الصرف (Phase System)

### 2.1 الهدف

**كل خطة صرف ممكن تحتوي على مراحل متعددة — كل مرحلة لها:**

- **مدة زمنية** (3 شهور، 6 شهور...).
- **تبدأ بعد كام شهر** من بداية البرنامج.
- **أدوية خاصة بها**.
- **تفاصيل كاملة**: كام علبة/شهر، التقسيمة، الخصم.

### 2.2 السيناريو


برنامج: علاج السكري
  └── خطة الصرف: "الخطة الأساسية"
        ├── المرحلة الأولى (0-3 شهور)
        │     ├── Metformin — 2 علبة/شهر — 3 مرات يومياً
        │     └── Insulin — 1 علبة/شهر — 2 مرات يومياً
        └── المرحلة الثانية (3-6 شهور)
              ├── Metformin — 3 علبة/شهر — 4 مرات يومياً
              └── Glimepiride — 1 علبة/شهر — 1 مرة يومياً


### 2.3 الكيانات

#### 2.3.1 `PSPDispensationPlanPhase`

**المسار:** `RubikCare.Domain\Entities\PSP\Core\PSPDispensationPlanPhase.cs`

```csharp
[Table("PSPDispensationPlanPhases")]
public class PSPDispensationPlanPhase
{
    [Key]
    public int PhaseID { get; set; }
    
    public int PlanID { get; set; }  // FK → PSPDispensationPlans (CASCADE)
    
    public string PhaseName { get; set; }   // "المرحلة الأولى"
    public int PhaseOrder { get; set; }     // 1, 2, 3...
    public int DurationMonths { get; set; } // 3, 6...
    public int StartAfterMonths { get; set; } // 0 = من بداية البرنامج
    public string? Description { get; set; }
    
    public bool IsActive { get; set; } = true;
    public DateTime CreatedDate { get; set; }
    public DateTime? LastModifiedDate { get; set; }
    
    // Navigation
    public virtual PSPDispensationPlan? Plan { get; set; }
    public virtual ICollection<PSPDispensationPlanPhaseMedication> PhaseMedications { get; set; }
}
```

#### 2.3.2 `PSPDispensationPlanPhaseMedication`

**المسار:** `RubikCare.Domain\Entities\PSP\Core\PSPDispensationPlanPhaseMedication.cs`

```csharp
[Table("PSPDispensationPlanPhaseMedications")]
public class PSPDispensationPlanPhaseMedication
{
    [Key]
    public int PhaseMedicationID { get; set; }
    
    public int PhaseID { get; set; }              // FK → PSPDispensationPlanPhases (CASCADE)
    public int ProgramMedicationID { get; set; }  // FK → PSPProgramMedications (NO_ACTION)
    
    public int QuantityPerMonth { get; set; }     // كام علبة/شهر
    public int? TimesPerDay { get; set; }         // 3 = ثلاث مرات يومياً
    public int? HoursBetweenDoses { get; set; }   // 8 = كل 8 ساعات
    public decimal DiscountPercentage { get; set; } // نسبة الخصم
    
    public bool IsActive { get; set; } = true;
    public DateTime CreatedDate { get; set; }
    public DateTime? LastModifiedDate { get; set; }
    
    // Navigation
    public virtual PSPDispensationPlanPhase? Phase { get; set; }
    public virtual PSPProgramMedication? ProgramMedication { get; set; }
}
```

### 2.4 ⚠️ قواعد الـ Foreign Keys

| العلاقة | OnDelete | السبب |
|---------|----------|-------|
| `Phase.PlanID → Plan` | **CASCADE** | لو الخطة اتمسحت، المراحل تتمسح |
| `PhaseMedication.PhaseID → Phase` | **CASCADE** | لو المرحلة اتمسحت، الأدوية تتمسح |
| `PhaseMedication.ProgramMedicationID → ProgramMedication` | **NO_ACTION** | يمنع مسح الدواء لو فيه مراحل بتشير ليه |

**⚠️ السبب:** `ProgramMedication` هو **بيانات مرجعية** (Master Data)، مش **بيانات تشغيلية**.

### 2.5 الـ Migration

**ID:** `20260923150028_AddPSPDispensationPlanPhases`

**الجداول الجديدة:**
- `PSPDispensationPlanPhases`.
- `PSPDispensationPlanPhaseMedications`.

**الأعمدة الجديدة:**
- `PSPDispensationPlanMedications.PhaseID` (nullable) — للتوافق.

---

## 🎯 الجزء الثالث: نظام التحاليل (Tests System)

> **⚠️ هذا الجزء مُستخلَص من `PspController.Tests.cs` — 38 endpoint.**

### 3.1 نظرة عامة

**نظام التحاليل = 8 مجموعات:**

| # | المجموعة | الوصف |
|:-:|:---|:---|
| **1** | **LabTest** (مرجعية) | قائمة التحاليل المتاحة (Master Data) |
| **2** | **RequiredTest** | التحاليل المطلوبة في برنامج |
| **3** | **TestResult** | نتائج التحاليل |
| **4** | **Attachment** | المرفقات (PDF, صور) |
| **5** | **PharmaView** | عرض الشركة (Privacy) |
| **6** | **Reminder** | التذكيرات |
| **7** | **PhaseRequiredTest** | ربط بمراحل |
| **8** | **Patient Mobile** | للموبايل |

### 3.2 ⚠️ منطق `RequiredTiming` (4 قيم)

**⚠️ هذا المنطق أساسي — لم يكن موثّقاً في `07` الأصلي.**

| القيمة | المعنى | المنطق |
|:---:|:---|:---|
| **1** | **Before** (قبل البدء) | يجب رفعها قبل `StartDate` |
| **2** | **During** (أثناء) | متاحة بعد `StartDate` |
| **3** | **After** (بعد N أيام) | بعد `StartDate + RequiredAtDay` |
| **4** | **Periodic** (دورية) | كل `FrequencyDays` |

**⚠️ التطبيق:**
- **Before** — يمنع بدء الرحلة العلاجية حتى رفعها.
- **During** — متاحة بعد البدء.
- **After** — مؤجلة N أيام بعد البدء.
- **Periodic** — متكررة.

### 3.3 ⚠️ منطق `EditWindow`

| نوع التحليل | مدة التعديل |
|:---|:---:|
| **Mandatory** (إلزامي) | **24 ساعة** |
| **غير Mandatory** | **168 ساعة** (7 أيام) |

**⚠️ التطبيق:**
- **`ComputeEditWindow(dto, lastResult, isMandatory)`**.
- **`CanEdit = elapsed.TotalHours <= editWindowHours`**.

### 3.4 ⚠️ نظام `Consent` (موافقة المريض)

**⚠️ كل رفع تحليل يحتاج موافقة صريحة.**

```csharp
ConsentGiven = true,
ConsentDate = DateTime.UtcNow,
ConsentText = dto.ConsentText ?? "أوافق على مشاركة هذا التحليل..."
```

**⚠️ مرتبط بـ `27-REPORTS` (Privacy + PDPL).**

### 3.5 ⚠️ Privacy في `PharmaView`

**⚠️ شركة الدواء ترى التحاليل — بدون بيانات المريض الشخصية.**

```csharp
PatientAnonymousId = $"PAT-{r.CaseID:D6}",

PatientAge = CalculateAge(...),
PatientGender = ...,
// ❌ لا اسم، لا هاتف
```

**⚠️ يُطابق `07-REPORTS` (Adherence Report).**

### 3.6 ⚠️ 3 خيارات لـ `ShowTo*`

```csharp
ShowToPatient
ShowToDoctor
ShowToPharma
```

**⚠️ يسمح للمرحلة بفلترة من يرى ماذا.**

### 3.7 ⚠️ 4 أنواع مرفقات

| النوع | Endpoint |
|:---|:---|
| **Form File** | `POST attachments` (multipart) |
| **Base64** | `POST attachments-base64` (Mobile) |
| **Download** | `GET attachments/{id}/download` |
| **View Base64** | `GET attachments/{id}/view-base64` (Modal) |

**⚠️ `view-base64` — محمي بـ Auth + 5MB limit.**

### 3.8 5 حالات للـ Test Status

| الحالة | متى |
|:---|:---|
| `Completed` | توجد نتيجة |
| `Active` | متاح للرفع |
| `Locked` | لم يأن الوقت |
| `Pending` | (مذكور في كود الحالة) |

### 3.9 `StartTreatment` — منطق ذكي

```
1. التحقق: StartDate == null؟
2. جلب mandatory قبل البدء
3. التحقق: كلها مرفوعة؟
4. لو ناقص → BadRequest + أسماء التحاليل الناقصة
5. لو كامل → StartDate = UtcNow
```

---

## 🎯 الجزء الرابع: تدفق المستخدمين (User Flow)

> **⚠️ هذا الجزء مُستخلَص من `USERS STEP FLOW`.**
أولا النص حرفي المشروح 
البداية من ناحية شركة الادوية  يتم عبر واجهة الويب وليس الموبايل في لوحة تحكم شركة الأدوية حيث تقوم الشركة بتصميم برنامج الدعم بكل ملحقاته ورورابطه والأدوية المدعومة وغير ذلك وخطط الصرف 
بعد اعتماد البرنامج وتحديد التخصص 
يظهر للمندوب وفقا لعضويته في الشركة المصممة للبرنامج 
يقوم المندوب بالدخول لشاشة برامج الدعم فيظهر له البرنامج بعد طبعا الانتقالمن المود الشخصي لوضع المندوب
 يقوم المندوبمن شاشة برامج الدعم باختيار برنامج ما ثم يقوم بتوليد دعوة مخصصة أو عامة وإرسالها إلى طبيب أو صيدلي 
يقوم الطبيب بعد عمل حساب في المنصة بإنشاء عيادة وإضافة أعضائها 
ثم يستخدم كود الدعوة إلى  برنامج الدعم المرسل له ونفس الأمر للصيدلي 
بعد هذا يظهر لهشاشة تفاصيل البرنامج يقوم بالموافقة والاشتراك في برنامج الدعم 
هذا كله في صفحة برامج الدعم الظاهرة في واجهة العيادة 
عند دعوة مريض يدخل الطبيب إلى صفحة برامج الدعم 
يظهر له بطاقات برامج الدعم المشترك بها وفي كل بطاقة زران 
زر تفاصيل البرنامج وزر دعوة مريض 
عند الضغط على زر دعوة مريض يفتح له شاشة تقوم بتوليد دعوة نصية بكود مكتوب مع QR code  يمكنه مشاركته مع المرضى 
وهذه الخطوة الأخيرة التي نريد اشتبدالها بإصدار كود موحد 
فهل هذا التدفق واضح 
طبعا المروض من جهة المريض أن يقوم بعمل حساب واستخدام الكود الموحد في البحث عن برنامج دعم وعندها يظهر له زر اشتركا في البرنامج 
يقوم بالضغط الزر فيتم توليد معرف فريد للمريض يربطه بالبرنامج العيادة الداعية له 
بعدها يمكنه أن يقوم بتوليد كود صرف للأدوية المدعومة وهكذا باقي التدفق 
### 4.1 تدفق المندوب (Rep)

> **الدور:** المستخدم الأول في المنصة، يمثل شركة الأدوية.

| الخطوة | الوصف | المسؤول | الصفحة / API |
|:---:|---|:---:|---|
| **1** | إنشاء حساب (تسجيل) | `المندوب` | `RegisterPage` |
| **2** | تسجيل الدخول | `المندوب` | `LoginPage` |
| **3** | الوصول إلى لوحة التحكم | `المندوب` | `PharmaCompanyDashboardPage` |
| **4** | إنشاء دعوة (لطبيب أو صيدلي) | `المندوب` | `POST api/rep/invitations/create` |
| **5** | مشاركة كود الدعوة مع الطبيب/الصيدلي | `المندوب` | مشاركة يدوية (واتساب / بريد) |

🔚 **نهاية تدفق المندوب**

### 4.2 تدفق الطبيب (Doctor)

> **الدور:** يستقبل دعوة من المندوب للاشتراك في برنامج دعم المريض (PSP).

| الخطوة | الوصف | المسؤول | الصفحة / API |
|:---:|---|:---:|---|
| **1** | استلام كود الدعوة من المندوب | `الطبيب` | يدويًا |
| **2** | تحميل تطبيق RubikCare | `الطبيب` | — |
| **3** | إنشاء حساب (تسجيل) | `الطبيب` | `RegisterPage` |
| **4** | تسجيل الدخول | `الطبيب` | `LoginPage` |
| **5** | اختيار الدور المهني "طبيب" | `الطبيب` | `ProfessionalStatusFlow` |
| **6** | إدخال ترخيص العيادة + رفع مستندات | `الطبيب` | `ProfessionalLicenseFlow` |
| **7** | انتظار موافقة المنصة | `النظام` | `ProfessionalLicenseFlow` (Pending) |
| **8** | إنشاء عيادة (بعد الموافقة) | `الطبيب` | `create-organization` (BlazorWebView) |
| **9** | البحث عن برنامج PSP باستخدام كود الدعوة | `الطبيب` | `PspEntryPage` |
| **10** | الاشتراك في البرنامج | `النظام` | `POST api/psp/entry` |
| **11** | الوصول إلى لوحة الطبيب | `الطبيب` | `ClinicDashboardPage` |
| **12** | (لاحقًا) إنشاء دعوات للمرضى | `الطبيب` | `POST api/psp/create-invitation` |

🔚 **نهاية تدفق الطبيب**

### 4.3 تدفق الصيدلي (Pharmacist)

> **الدور:** يستقبل دعوة من المندوب، ومسؤول عن تأكيد صرف الأدوية للمرضى.

| الخطوة | الوصف | المسؤول | الصفحة / API |
|:---:|---|:---:|---|
| **1** | استلام كود الدعوة من المندوب | `الصيدلي` | يدويًا |
| **2** | تحميل تطبيق RubikCare | `الصيدلي` | — |
| **3** | إنشاء حساب (تسجيل) | `الصيدلي` | `RegisterPage` |
| **4** | تسجيل الدخول | `الصيدلي` | `LoginPage` |
| **5** | اختيار الدور المهني "صيدلي" | `الصيدلي` | `ProfessionalStatusFlow` |
| **6** | إدخال ترخيص الصيدلية + رفع مستندات | `الصيدلي` | `ProfessionalLicenseFlow` |
| **7** | انتظار موافقة المنصة | `النظام` | `ProfessionalLicenseFlow` (Pending) |
| **8** | إنشاء صيدلية (بعد الموافقة) | `الصيدلي` | `create-organization` (BlazorWebView) |
| **9** | البحث عن برنامج PSP باستخدام كود الدعوة | `الصيدلي` | `PspEntryPage` |
| **10** | الاشتراك في البرنامج | `النظام` | `POST api/psp/entry` |
| **11** | الوصول إلى لوحة الصيدلي | `الصيدلي` | `PharmacyDashboardPage` |
| **12** | تأكيد صرف الأدوية للمرضى | `الصيدلي` | `POST api/dispense/validate-token` + `confirm` |

🔚 **نهاية تدفق الصيدلي**

### 4.4 تدفق المريض (Patient)

الدور: يستقبل دعوة من الطبيب (أو يمسح QR العيادة)، ويحصل على الدواء من الصيدلية.

#### المسار الأول: الاشتراك عبر دعوة فردية (`PSPInvitation`)
الخطوة | الوصف | المسؤول | الصفحة / API
---|---|---|---
1 | استلام كود الدعوة من الطبيب | المريض | يدويًا
2 | تحميل تطبيق RubikCare | المريض | —
3 | إنشاء حساب (تسجيل) | المريض | RegisterPage
4 | تسجيل الدخول | المريض | LoginPage
5 | إدخال كود الدعوة للبحث عن برنامج PSP | المريض | PspEntryPage
6 | الاشتراك في البرنامج | النظام | POST api/psp/entry
7 | استلام رمز الصرف (TokenCode) | النظام | Response من api/psp/entry
8 | مشاركة رمز الصرف مع الصيدلي | المريض | يدويًا
9 | فتح صفحة التذكيرات (بعد تأكيد الصرف) | المريض | MedicationScheduleFlow
10 | تعيين موعد الجرعة الأولى | المريض | MedicationScheduleFlow
11 | توليد مواعيد الصرف التالية تلقائيًا | النظام | تلقائيًا

#### المسار الثاني: الاشتراك عبر QR الموحد (`ClinicProgramReferral`) ⭐ جديد
الخطوة | الوصف | المسؤول | الصفحة / API
---|---|---|---
1 | مسح QR العيادة (كود ثابت: عيادة + برنامج) | المريض | PspEntryPage (كاميرا)
2 | النظام يتعرف على العيادة والبرنامج تلقائياً | النظام | POST api/psp/entry (مع كود REF-)
3 | الاشتراك في البرنامج (إنشاء PSPPatient + PSParticipation) | النظام | HandleClinicReferralEntry
4 | ⭐ إنشاء PSPeRX + PSPeRXItems تلقائياً | النظام | (مطلوب — انظر 12.7)
5 | فتح صفحة تفاصيل البرنامج (PspDetailComponent) | المريض | PspDetailComponent
6 | استعراض الأدوية المستحقة (تبويب "خطة الصرف" / MedicineGuidePage) | المريض | MedicineGuidePage
7 | اختيار الأدوية وتوليد توكن الصرف | المريض | POST api/dispense/generate-token
8 | عرض QR / TokenCode | المريض | QR Modal
9 | مشاركة التوكن مع الصيدلي | المريض | Share / Copy / Send
10 | (اختياري) تطبيق النقاط على التوكن | المريض | POST api/dispense/apply-points

🔚
🔚 **نهاية تدفق المريض**

### 4.5 حالات الدعوة (Invitation Status)

| الحالة | المعنى | وقت الحدوث |
|:---:|---|:---:|
| `PENDING` | دعوة مرسلة ولم تُستخدم بعد | بعد إنشاء الدعوة مباشرة |
| `ACCEPTED` | تم قبول الدعوة (قبل إكمال التسجيل) | عند استخدام الكود في `PspEntryPage` |
| `USED` | تم استخدام الدعوة بالكامل | بعد اكتمال الاشتراك في البرنامج |
| `EXPIRED` | انتهت صلاحية الدعوة | بعد 30 يوم من الإنشاء |

### 4.6 قاعدة البيانات — تحديث العلاقات

**عند قبول الدعوة (الخطوة 10 للطبيب/الصيدلي)، يتم تحديث:**

```sql
-- تحديث الدعوة
UPDATE PSPInvitations 
SET Status = 'USED',
    UsedByUserID = @UserProfileId,
    UsedDate = GETDATE(),
    ResultingParticipationParticipationID = @ParticipationId
WHERE InvitationToken = @InvitationCode;

-- تحديث المشاركة بربطها بالدعوة
UPDATE PSPParticipations 
SET InvitationID = @InvitationId
WHERE ParticipationID = @ParticipationId;
```

**⚠️ خطأ إملائي مُكتشف:** `ResultingParticipationParticipationID` — مكرر "Participation" مرتين. الصحيح: `ResultingParticipationID`.


### 4.7 المهام الفنية المطلوبة

المهمة | الوصف | الحالة
---|---|---
تحديث POST api/psp/entry | ربط الدعوة بالمشاركة تلقائيًا | ✅ مكتمل
تحديث POST api/rep/invitations/create | توليد كود دعوة صالح | ✅ مكتمل
إنشاء صفحة MyNetworkPage | شبكة المندوب | ✅ مكتمل
إنشاء صفحة MyInvitationsPage | سجل الدعوات (للمندوبين) | ✅ مكتمل
تعديل GetMyDoctors و GetMyPharmacies | قراءة الدعوات ذات الحالة USED | ⏳ مؤجل (انظر 13-MEDICAL-RECORD)
إنشاء PSPeRX تلقائياً عند الاشتراك عبر QR | انظر القسم 12.7 | ❌ لم يبدأ (متبقي حاسم)
```

---


---
# [#61] 📘 `05-PSP` — v2.0 (Part 2)

---

## 📌 الجزء الخامس: نظام النقاط في PSP (Points Integration)

### 5.1 نظرة عامة

**⚠️ من `06-POINTS` (المُدمج من `26`):**

**نظام النقاط في PSP = 5 أحداث من 7:**

| # | الحدث | الموقع | الحالة |
|:-:|:---|:---|:---:|
| 1 | `PATIENT_INVITED` | `PSPEnrollmentService` | ✅ |
| 2 | `PATIENT_ENROLLED` | `PSPEnrollmentService` | ✅ |
| 3 | `ERX_CREATED` | `PSPEnrollmentService` | ✅ |
| 4 | `DISPENSATION_COMPLETED` | `DispenseController` | ✅ |
| 5 | `REFILL_COMPLETED` | `DispenseController` | ✅ |
| 6 | `PROGRAM_COMPLETED` | مؤجل | ⏸️ |
| 7 | `LAB_TEST_UPLOADED` | مؤجل | ⏸️ |

### 5.2 كيف تُمنح النقاط؟

**⚠️ الربط الفعلي:**

```
1. حدث (مثل: PATIENT_ENROLLED)
   ↓
2. PSPEnrollmentService يستدعي:
   TryAwardPointsViaOrchestratorAsync
   ↓
3. بناء PointsContext:
   - OrganizationID
   - PatientID
   - UserID
   ↓
4. IEarnPointsOrchestrator.AwardByCampaignAsync(
      campaignId: programId,
      pointSystemTypeID: 1,  // PSP
      activityTypeId: PATIENT_ENROLLED,
      context: PointsContext,
      ...
   )
   ↓
5. لكل Rule نشطة:
   - Balance + Transaction
```

**⚠️ ملاحظة:** الـ `CampaignID` = `ProgramID` — لأن كل برنامج PSP = حملة تسويقية.

### 5.3 الكود الفعلي (من `PSPEnrollmentService`)

```csharp
// في PSPEnrollmentService
private async Task TryAwardPointsViaOrchestratorAsync(
    int patientId, int programId, int activityTypeId,
    string referenceType, int referenceId, int? currentUserId)
{
    try
    {
        // 1. جلب المريض
        var patient = await _patientService.GetByIdAsync(patientId);
        if (patient == null) return;

        // 2. تحديد OrganizationID
        int? organizationId = patient.InvitedByOrganizationID;
        if (organizationId == null && patient.ParticipationID > 0)
        {
            var participation = await _dbFactory.ExecuteReadOnlyAsync(...);
            organizationId = participation?.ParticipantOrganizationID;
        }

        if (organizationId == null) return;

        // 3. بناء PointsContext
        // ⭐ ملاحظة: CaseID في PointsContext يحمل قيمة PatientProfileID (وليس CaseID من PSPPatient)
        var context = new PointsContext
        {
            OrganizationID = organizationId.Value,
            CaseID = patient.PatientProfileID,   // ⭐ PatientProfileID (وليس patient.PatientID)
            UserID = patient.PatientProfileID
        };

        // 4. استدعاء Orchestrator
        var result = await _pointsOrchestrator.AwardByCampaignAsync(
            campaignId: programId,
            pointSystemTypeID: 1,  // PSP
            activityTypeId: activityTypeId,
            context: context,
            referenceType: referenceType,
            referenceId: referenceId,
            currentUserId: currentUserId);
    }
    catch (Exception ex)
    {
        _logger.LogWarning(ex, "⚠️ [Points] Failed to award points");
    }
}
```

---


**⚠️ معزول:** أي فشل في النقاط **لا يُفشل** العملية الأصلية.

### 5.4 الـ Controllers المُتَعلقة

**⚠️ 5 Controllers في `Api.Web/Controllers/PSP/Points/`:**

| Controller | Endpoints | الوظيفة |
|:---|:---:|:---|
| `PointSchemesController` | 13 | إدارة Schemes |
| `PointRulesController` | 5 | إدارة Rules |
| `PointBalancesController` | 7 | أرصدة |
| `PointEarningController` | 1 | سجل معاملات |
| `PointRedeemController` | 8 | طلبات استرداد |
| `PointLookupsController` | 4 | Lookups |

**⚠️ التفاصيل الكاملة في `06-POINTS`.**

---

## 📌 الجزء السادس: الـ API Endpoints (ملخص من `09-API-GUIDE`)

### 6.1 `PspController` (12 ملف — 62 endpoint)

**⚠️ التفاصيل الكاملة في `09-API-GUIDE`.**

| الملف | Endpoints | التفاصيل |
|:---|:---:|:---|
| `PspController.Programs.cs` | 4 | البرامج (2 عام + 2 Temp ⚠️) |
| `PspController.Invitations.cs` | 2 | دعوات المرضى (Doctor → Patient) |
| `PspController.RepInvitations.cs` | 2 | دعوات المندوب (Rep → Org) |
| `PspController.Enrollment.cs` | 2 | Participate + Unsubscribe (⚠️ قديم) |
| `PspController.Unsubscribe.cs` | 1 | Unsubscribe (UseCase) |
| `PspController.Entry.cs` | 1 | PspEntry |
| `PspController.DispensationPlans.cs` | 6 | مراحل خطة الصرف |
| `PspController.Links.cs` | 3 | روابط البرنامج |
| `Pspcontroller.patientdetails.cs` | 1 | تفاصيل برنامج المريض |
| `PspController.Tests.cs` | 38 | نظام التحاليل الكامل |
| `PspController.Helpers.cs` | 0 | Helpers |

### 6.2 Controllers مساعدة

| Controller | Endpoints |
|:---|:---:|
| `DispensationPlansController` | 5 |
| `PharmaCompanyMedicationsController` | 18 |
| `RemindersController` | 8 |
| Handler | الدور |
|---|---|
| `GenerateDispensationTokenHandler` | توليد التوكن (Idempotency + حساب الأسعار + eRxItems فقط) |
| `ValidateTokenHandler` | التحقق من التوكن (ProgramId + Items PENDING + الأسعار المُخزنة) |
| `ConfirmDispensationHandler` | تأكيد الصرف (Partial/Full + نقاط لكل DispensationItem) |
| `ApplyPointsToTokenHandler` | تطبيق النقاط على التوكن الحالي |
| `GetMyPspOrdersHandler` | جلب طلبات المريض |
---
## 🆕 v2: تكامل العيادات والوصفات متعددة الأدوية (Clinic Integration & Multi-Medication eRX)

> **تاريخ الإضافة:** نوفمبر 2026  
> **الحالة:** قيد التطوير  
> **ملاحظة:** هذا القسم يضيف وظائف جديدة ولا يلغي أو يعدل أي مما ورد في الأقسام السابقة.

### 🎯 الأهداف
1. تمكين الطبيب من كتابة وصفة تحتوي على **أدوية متعددة** (مدعومة وغير مدعومة) في سجل واحد.
2. فصل "الوصفة الطبية العامة" عن "وصفة الدعم" مع إمكانية الربط بينهما.
3. توفير **كود إحالة ثابت** للعيادة يقلل الاحتكاك في عملية اشتراك المرضى.
4. دعم سيناريوهات المرضى الثلاثة: بدون حساب / حساب جديد / مريض قديم.

### 📦 الكيانات الجديدة

#### ClinicProgramReferral ⭐
كود إحالة ثابت يربط عيادة ببرنامج دعم.
- **الحقول:** `ClinicID`, `ProgramID`, `ReferralCode` (فريد), `QrData`, `IsActive`
- **الدور:** نقطة الدخول الموحدة لجميع سيناريوهات المرضى. عند مسح المريض لهذا الكود، يتعرف النظام على العيادة والبرنامج تلقائياً.
- **العلاقة مع PSPInvitation:** لا يحل محله، بل يعمل بالتوازي معه. `PSPInvitation` للدعوات الفردية، و`ClinicProgramReferral` للكود الثابت المتعدد الاستخدام.

#### Prescription (رأس الوصفة العامة - Clinic Domain)
وصفة طبية مستقلة عن برامج الدعم، تابعة للعيادة.
- **الحقول:** `PrescriptionID`, `PrescriptionCode` (للمشاركة عبر واتساب/QR), `CaseID`, `DoctorID`, `ClinicID`, `PrescriptionDate`, `Notes`
- **الرؤية المستقبلية:** سينتقل هذا الكيان لقاعدة بيانات العيادة المستقلة عند فصل وحدة أعمال إدارة العيادات.

#### PrescriptionItem (تفاصيل الوصفة العامة - Clinic Domain)
- **الحقول:** `PrescriptionItemID`, `PrescriptionID` (FK), `MedicationID`, `Dosage`, `Frequency`, `Instructions`, `TotalQuantity`
- **الربط الاختياري بالدعم:** `LinkedPspERxItemID` (int? nullable) → إذا كان الدواء مدعوماً، يتم ربطه بسجل `PSPeRXItem` المقابل.

#### PSPeRX (رأس وصفة الدعم - PSP Domain) ⭐ مُعدّل
- **التعديل عن النسخة السابقة:** `MedicationID` أصبح **nullable** (كان إلزامياً `[Required]`).
- **الحقول:** `ERxID`, `ERxCode`, `CaseID`, `DoctorID`, `ProgramID` (إلزامي), `PrescriptionDate`, `Notes`, `Status`
- **الدور:** يمثل الوصفة المرتبطة ببرنامج دعم محدد. يحتفظ بجميع علاقاته القائمة مع `PSPDispensation` و`PSPPatient`.

#### PSPeRXItem ⭐ جديد (تفاصيل الأدوية المدعومة)
- **الحقول:** `ERxItemID`, `ERxID` (FK إلى PSPeRX), `ProgramMedicationID` (FK إلى PSPProgramMedication), `Dosage`, `Frequency`, `Instructions`, `Quantity`
- **تعديل نظام التناول (Override):** 
  - `OverrideTimesPerDay` (int? nullable)
  - `OverrideQuantityPerDispense` (int? nullable)
  - `IsOverridden` (bool) → لتتبع ما إذا كان الطبيب قد عدّل الإعدادات الافتراضية المحددة من شركة الأدوية.
- **القيد:** لا يمكن إضافة دواء غير موجود في `PSPProgramMedication` للبرنامج المختار. المصدر الحقيقي للأدوية المدعومة ونظام صرفها يظل `PSPProgramMedication` و`PSPDispensationPlanPhaseMedication`.

### 🔄 تدفق عمل الطبيب (Workflow)

1. الطبيب يفتح صفحة كتابة وصفة لمريض.
2. يختار المريض من قائمة مرضاه في العيادة.
3. **للأدوية العادية (غير المدعومة):** يضيفها مباشرة → تُنشأ `PrescriptionItem` فقط (`LinkedPspERxItemID = null`).
4. **للأدوية المدعومة:**
   - يختار برنامج دعم من قائمة برامعه المشتركة (`PSPParticipation`).
   - تظهر له قائمة `PSPProgramMedication` الخاصة بهذا البرنامج، مع تفاصيل الصرف والتناول المحددة من الشركة (`PSPDispensationPlanPhaseMedication`).
   - يختار دواءً أو أكثر من هذه القائمة (ليس جميعها بالضرورة).
   - إذا سمح البرنامج بتعديل نظام التناول، تظهر حقول `TimesPerDay` و`QuantityPerDispense` قابلة للتعديل.
   - عند الحفظ:
     - تُنشأ `PSPeRX` مرتبطة بالبرنامج والمريض.
     - تُنشأ `PSPeRXItems` للأدوية المختارة.
     - تُنشأ `PrescriptionItems` مقابلة، كل منها مرتبط بـ `LinkedPspERxItemID`.

### 👥 سيناريوهات المرضى

| السيناريو | الإجراء التقني | الكيانات المعنية |
|---------|---------------|-----------------|
| **مريض بدون حساب** | الطبيب يكتب وصفة → يولد `PrescriptionCode` للمشاركة → المريض يستخدمه لاحقاً للتسجيل | `Prescription`, `PrescriptionItem` |
| **مريض جديد (داخل العيادة)** | يمسح `ClinicProgramReferral` QR → يظهر البرنامج والعيادة → يشترك → يحجز موعداً فورياً → يظهر للطبيب → يكتب الوصفة | `ClinicProgramReferral`, `PSPPatient`, `Prescription`, `PSPeRX` |
| **مريض قديم (متابعة)** | يمسح نفس QR → النظام يتعرف عليه عبر `UserProfileID` → يجد اشتراكه فعالاً في `PSPPatient` → يفتح شاشة حجز متابعة → الطبيب يكتب وصفة جديدة مرتبطة بنفس `CaseID` | `ClinicProgramReferral`, `PSPPatient`, `Prescription`, `PSPeRX` |

### 🔮 الرؤية المستقبلية (Scalability)
- `Prescription` و`PrescriptionItem` سينتقلان لقاعدة بيانات العيادة المستقلة عند اكتمال وحدة أعمال إدارة العيادات.
- `PSPeRX` و`PSPeRXItem` سيبقيان في قاعدة PSP المركزية.
- الربط بين القاعدتين سيتم عبر `LinkedPspERxItemID` كـ Foreign Key اختياري، أو عبر API/Event Bus بعد الفصل الكامل.
- تفعيل `DoctorNote` و`PSPRequiredDataEntry` في واجهة الطبيب والمريض ضمن نفس التدفق.
---

## 📌 الجزء السابع: الـ UI

### 7.1 المكونات في `Shared.UI`

**⚠️ 8 مكونات PSP:**

| # | المكوّن | الوظيفة |
|:-:|:---|:---|
| 1 | `PspAboutPage.razor` | عن برامج الدعم |
| 2 | `PspGateway.razor` | بوابة PSP |
| 3 | `PspSearch.razor` | بحث برامج |
| 4 | `PspEntry.razor` | دخول برنامج |
| 5 | `PspScheduleSetup.razor` | إعداد جدولة |
| 6 | `PspDetailComponent.razor` | تفاصيل برنامج |
| 7 | `ProgramDetailsComponent.razor` | تفاصيل برنامج (طبيب) |
| 8 | **`PointDashboard.razor`** ⭐ | **محفظة النقاط (جديد)** |

### 7.2 الصفحات في `Rubikcare.Web`

| # | الصفحة | المسار |
|:-:|:---|:---|
| 1 | `PSPProgramsList.razor` | `/psp/programs` |
| 2 | `PSPProgramDetails.razor` | `/psp/programs/{id}` |
| 3 | `PSPProgramEdit.razor` | `/psp/programs/{id}/edit` |
| 4 | `PSPStep0_BasicInfo.razor` | خطوة 0 |
| 5 | `PSPStep1_SpecsMeds.razor` | خطوة 1 |
| 6 | `PSPStep2_Budget.razor` | خطوة 2 |
| 7 | `PSPStep2_DispensationPlans.razor` | خطوة 2 (خطط الصرف) |
| 8 | `PSPStep2b_PointScheme.razor` | خطوة 2ب (نظام النقاط) |
| 9 | `PSPStep3_RequiredTests.razor` | خطوة 3 (التحاليل) — ⚠️ قد لا يكون موجوداً |
| 10 | `PSPStep3_Review.razor` | خطوة 3 (مراجعة) |
| 11 | `PSPStep_Links.razor` | روابط |

### 7.3 الصفحات في `PWA`

| # | الصفحة | المسار |
|:-:|:---|:---|
| 1 | `PspEntryPage.razor` | `/psp/entry` |
| 2 | `PspGatewayPage.razor` | `/psp/gateway` |
| 3 | `PspSearchPage.razor` | `/psp/search` |
| 4 | `PspDetailPage.razor` | `/psp/{id}` |
| 5 | `PointsDashboardPage.razor` | `/psp/points` |

### 7.4 الصفحات في `MAUI`

**⚠️ من الجرد السابق:**

| # | الصفحة | المسار |
|:-:|:---|:---|
| 1 | `PspEntryPage.xaml` | — |
| 2 | `PspDetailPage.xaml` | — |
| 3 | `PointsDashboardPage.xaml` | — |

### 7.5 الـ CSS

**⚠️ من `10-UI-STYLE-GUIDE`:**

**الملفات في `Shared.UI/wwwroot/css/_pages/Organization/PSP/`:**

```
PSP/
├── psp-detail.css
├── PSPProgramsList.css
├── PSPProgramDetails.css
├── PSPProgramsEdit.css
├── psp-search.css
├── PSPEditSteps/
│   ├── PSPStep0_BasicInfo.css
│   ├── PSPStep1_SpecsMeds.css
│   ├── PSPStep2_Budget.css
│   ├── PSPStep2_DispensationPlans.css
│   ├── PSPStep2b_PointScheme.css
│   ├── PSPStep_Links.css
│   ├── PSPStep3_Review.css
│   └── PSPRequiredTestsSection.css
├── program-details.css
├── invite-patient.css
├── join.css
└── Points/
    ├── point-dashboard.css
    ├── ppm-program-manage.css
    └── beneficiary-type-selector.css
```

**⚠️ الاستيراد:** من `_pspbundle.css` → `main.css`.

---

## 📌 الجزء الثامن: مفاتيح الترجمة

### 8.1 Module: `PSP`

**⚠️ المفاتيح الأساسية (من `07` v1):**

| البادئة | الوصف |
|:---|:---|
| `PSP.DP.MODAL.TAB_*` | تابين الـ Modal |
| `PSP.DP.PHASES.*` | قسم المراحل |
| `PSP.DP.PHASE_MODAL.*` | Modal المرحلة |
| `PSP.DP.MED_MODAL.*` | Modal الدواء |
| `PSP.DP.MSG.*` | رسائل |
| `PSP.DP.UNIT.*` | وحدات |

**⚠️ ~41 مفتاح جديد لـ Phase System.**

### 8.2 مفاتيح إضافية (من Tests System)

| المفتاح | القيمة |
|:---|:---|
| `PSP.TESTS.TITLE` | "التحاليل" |
| `PSP.TESTS.REQUIRED` | "مطلوب" |
| `PSP.TESTS.OPTIONAL` | "اختياري" |
| `PSP.TESTS.TIMING.BEFORE` | "قبل البدء" |
| `PSP.TESTS.TIMING.DURING` | "أثناء الرحلة" |
| `PSP.TESTS.TIMING.AFTER` | "بعد N أيام" |
| `PSP.TESTS.TIMING.PERIODIC` | "دوري" |
| `PSP.TESTS.STATUS.ACTIVE` | "متاح" |
| `PSP.TESTS.STATUS.LOCKED` | "مقفل" |
| `PSP.TESTS.STATUS.COMPLETED` | "مكتمل" |
| `PSP.TESTS.CONSENT.TEXT` | "أوافق على مشاركة..." |
| `PSP.TESTS.UPLOAD` | "رفع ملف" |
| `PSP.TESTS.VIEW` | "عرض" |

### 8.3 قاعدة صارمة

**⚠️ من `04-TRANSLATION`:**

- **`N''` prefix للعربية.**
- **`MERGE` بدلاً من `INSERT`/`UPDATE`.**
- **`ResourceKey` + `Module` = مفتاح مركب.**

---

## 📌 الجزء التاسع: الاختبارات + Troubleshooting

### 9.1 سيناريوهات E2E المطلوبة

**⚠️ من `23-TECHNICAL_DEBT` (المُدمج في `00B`):**

| # | السيناريو | الحالة |
|:-:|:---|:---:|
| **1** | **Rep → Doctor**: إنشاء دعوة → قبول | ✅ |
| **2** | **Rep → Pharmacy**: إنشاء دعوة → قبول | ✅ |
| **3** | **Doctor → Patient**: إنشاء دعوة → قبول → Token | ⚠️ جزئي |
| **4** | **Patient → Dispense**: Token → Validate → Confirm | ✅ |
| **5** | **Points**: منح النقاط في 5 أحداث | ✅ |
| **6** | **Tests**: رفع تحليل → موافقة → عرض للشركة | ⚠️ جزئي |

### 9.2 المشاكل المعروفة

|# | المشكلة | الحالة|
|:-:|:---|:---:|
|1 | POST api/psp/entry — لا يربط الدعوة بالمشاركة | ✅ تم الإصلاح (يدعم ClinicProgramReferral)|
|2 | ResultingParticipationParticipationID — خطأ إملائي | ✅ تم الإصلاح|
|3 | programs-temp + program-details-temp — endpoints مؤقتة | ✅ تم الحذف|
|4 | Unsubscribe مكرر (في Enrollment.cs + Unsubscribe.cs) | ✅ تم الإصلاح|
|5 | PharmaciesCount Hardcoded في patientdetails | ❌ مفتوح|
|6 | PSPStep3_RequiredTests.razor — قد لا يكون موجوداً | ❌ مفتوح|
|7 | PSPEnrollmentService يستدعي IGenericService<T> (LVL 2) | ❌ مفتوح|
|8 | ⭐ توليد توكنات متعددة لنفس المريض| 8 | ⭐ توليد توكنات متعددة لنفس المريض (بدون Idempotency) | ✅ تم الإصلاح (الفحص المسبق في GenerateDispensationTokenHandler) |
| 9 | ⭐ الأسعار (UnitPrice, PatientPayment, PSPCoverage) لا تظهر | ✅ تم الإصلاح (ValidateTokenHandler يستخدم القيم المُخزنة) |
| 10 | ⭐ PhaseStartDate / PhaseEndDate فارغتان | ✅ تم الإصلاح (استخدام JoinDate كـ fallback) |
| 11 | ⭐ مفاتيح ترجمة ناقصة (SHARED.PSP_DETAIL.*) | ✅ تمت الإضافة |
| 12 | ⭐ الصرف بدون وصفة (ERxID = NULL) — توكنات يتيمة | ✅ تم الإصلاح (منع الصرف بدون وصفة + EnsureERxExistsForNewPatientAsync) |
| 13 | ⭐ الصرف الجزئي (Partial Dispense) | ✅ تم التنفيذ (PSPDispensationItem + ConfirmDispensationHandler) |
| 14 | ⭐ تأكيد الاستلام (ConfirmReceipt) — PARTIALLY_DISPENSED | ✅ تم الإصلاح (يبقى PARTIALLY_DISPENSED مع TokenUsedBy=CONFIRMED_PARTIAL) |

### 9.3 Troubleshooting — مشاكل شائعة

#### مشكلة: "التحليل لا يظهر للمريض"

**السبب المحتمل:** `ShowToPatient = false`.
**الحل:** تحقق من `PSPRequiredTest.ShowToPatient`.

#### مشكلة: "النقاط لا تُمنح"

**السبب المحتمل:** `PSPProgramPointScheme` غير موجود للبرنامج.
**الحل:**
```sql
SELECT * FROM PSPProgramPointSchemes WHERE SourceEntityID = @ProgramId;
```

#### مشكلة: "الصيدلي لا يرى الطلب"

**السبب المحتمل:** `Dispensation.TokenUsed = true` أو `Status != "ACTIVE"`.
**الحل:** تحقق من `PSPDispensation.Status`.

---

## 🆕 الجزء  العاشر: دعم تعدد الأدوية والمراحل (Multi-Medication & Partial Dispense)

**تاريخ الإضافة:** ديسمبر 2026
**الحالة:** ✅ Backend مكتمل — الواجهات قيد التطوير

### 10.1 الهدف
تمكين النظام من دعم برامج دعم تحتوي على **عدة أدوية** و **مراحل صرف متعددة**، مع السماح للطبيب بكتابة وصفة (eRX) تشمل بعض هذه الأدوية، والسماح للصيدلي بـ **الصرف الجزئي** (صرف دواء أو أكثر وتأجيل الباقي).

### 10.2 الكيانات الجديدة والمعدلة
- **`PSPDispensationItem` (جديد):** يمثل تفاصيل صرف دواء واحد داخل توكن. يحتوي على `ProgramMedicationID`، `PlannedQuantity`، `QuantityDispensed`، `Status` (PENDING/DISPENSED)، و `ERxItemID` (nullable لدعم حالة عدم وجود وصفة).
- **`PSPeRX` (معدل):** 
  - `MedicationID` أصبح `nullable` (لدعم وصفات متعددة الأدوية).
  - `DoctorID` (int) يمثل `UserProfileID`.
  - إضافة `ClinicID` و `PrescriptionID` و `IsActive`.
- **`PSPeRXItem` (معدل):**
  - إضافة `IsActive` (لاستبعاد الطبيب لدواء معين دون حذفه).
  - إضافة `RefillIntervalDays` (Snapshot من `PhaseMedication` لتحديد موعد الصرف التالي).
- **`PSPDispensation` (معدل):**
  - `ERxID` أصبح `nullable` (لدعم الحالة التي يتم فيها الصرف بناءً على خطة الصرف فقط دون وصفة eRX).
  - إضافة `PhaseID` (لتسجيل المرحلة النشطة وقت التوليد).
  - إضافة `DispensationItems` (Navigation Property).

### 10.3 منطق توليد التوكن (GenerateDispensationTokenHandler)

تم إعادة كتابة المنطق ليدعم الحالات التالية:

#### 10.3.1 منع الصرف بدون وصفة (eRx = null)
- لا يمكن توليد توكن صرف بدون وجود `PSPeRX` نشطة.
- إذا لم توجد وصفة، يُرجع الـ Handler خطأً: `"لا توجد وصفة طبية نشطة. يرجى مراجعة العيادة لإنشاء وصفة."`
- **الاستثناء (للمشتركين القدامى):** إذا لم توجد وصفة، يقوم الـ Handler بإنشاء `PSPeRX` + `PSPeRXItems` تلقائياً من `PSPProgramMedication` (بعد التحقق من وجود `Participation` نشطة)، ثم يكمل توليد التوكن. (هذا حل مؤقت — انظر 12.7 للمنطق النهائي).

#### 10.3.2 الفحص المسبق (Idempotency Check)
- قبل إنشاء أي توكن جديد، يتحقق الـ Handler من وجود توكن نشط لنفس `ERxID`:
```csharp
var activeToken = await _dbFactory.ExecuteReadOnlyAsync(async ctx => {
    var db = (DbContext)ctx;
    return await db.Set<PSPDispensation>()
        .AsNoTracking()
        .Where(d => d.ERxID == eRx.ERxID)
        .Where(d => d.TokenUsed == false && d.TokenExpiryDate > DateTime.UtcNow
                 && (d.Status == "GENERATED" || d.Status == "PENDING_APPROVAL" || d.Status == "APPROVED"))
        .OrderByDescending(d => d.CreatedDate)
        .FirstOrDefaultAsync();
});
```
- إذا وُجد توكن نشط، يُرجع نفس التوكن (مع رسالة توضيحية) ولا ينشئ توكن جديد.

#### 10.3.3 تحديد المصدر (eRxItems فقط)
- بعد منع الصرف بدون وصفة، المصدر الوحيد للأدوية هو `PSPeRXItems`:
```csharp
var eRxItems = await _dbFactory.ExecuteReadOnlyAsync(async ctx => {
    var db = (DbContext)ctx;
    return await db.Set<PSPeRXItem>()
        .AsNoTracking()
        .Where(i => i.ERxID == eRx.ERxID && i.IsActive)
        .ToListAsync();
});
```
- **لا** يتم قراءة الأدوية من `PSPDispensationPlanPhaseMedications` مباشرة (إلا في حالة إنشاء الوصفة التلقائية للمشتركين القدامى).

#### 10.3.4 فلترة الأدوية المختارة
- إذا تم تمرير `SelectedProgramMedicationIds` في الـ Command، يتم فلترة `eRxItems` بناءً عليها.

#### 10.3.5 تحديد الأدوية المستحقة (NextDueDate)
- لكل دواء في `eRxItems`، يتم حساب `NextDueDate` بناءً على `RefillIntervalDays` وآخر تاريخ صرف (`PSPDispensationItems.DispenseDate`):
```csharp
var baseDate = lastDispensed ?? participation.JoinDate;
var nextDue = baseDate.AddDays(source.RefillIntervalDays);
if (today >= nextDue) { dueItems.Add(...); }
```
- إذا لم توجد أدوية مستحقة، يُرجع الـ Handler خطأً مع أقرب تاريخ استحقاق.

#### 10.3.6 حساب الأسعار (UnitPrice, PatientPayment, PSPCoverage)
- لكل دواء مستحق، يتم جلب `MedicinePrice` من `PSPProgramMedication.Medication`.
- يتم حساب `PatientPayment` و `PSPCoverage` بناءً على `SupportType`:
  - **PERCENTAGE:** `PatientPayment = UnitPrice * (1 - SupportValue / 100)`، `PSPCoverage = UnitPrice - PatientPayment`.
  - **FIXED:** `PSPCoverage = SupportValue`، `PatientPayment = Math.Max(0, UnitPrice - PSPCoverage)`.
- يتم حفظ هذه القيم في `PSPDispensationItems` (UnitPrice, PatientPayment, PSPCoverage).

#### 10.3.7 خصم النقاط (PointsToRedeem)
- إذا تم تمرير `PointsToRedeem > 0`:
  - يتحقق الـ Handler من `PSPProgramPointScheme` و `PSPProgramPointBalance`.
  - يخصم النقاط من الرصيد (مع `UPDLOCK, ROWLOCK`).
  - يحسب `DiscountAmount = PointsToRedeem * MonetaryValuePerPoint`.
  - يُنشئ `PSPProgramPointTransaction` بنوع `RedeemDispensation` (TransactionTypeID = 9).
  - **Idempotency:** يتحقق من `AnyAsync(ReferenceType == "DISPENSATION" && ReferenceID == dispensation.DispensationID && TransactionTypeID == RedeemDispensation)` قبل الخصم.

#### 10.3.8 حساب الإحصائيات
- `ItemCount = result.Items.Count`
- `TotalOriginalPrice = Σ (UnitPrice × PlannedQuantity)`
- `TotalPatientPays = Σ PatientPayment`
- `TotalPSPCoverage = Σ PSPCoverage`
---
## 🆕 الجزء الثاني عشر: Medical Record (السجل الطبي)

> **ملاحظة:** هذا القسم سيتم توثيقه بشكل منفصل في وثيقة `13-MEDICAL-RECORD.md`. هذا ملخص للمتطلبات.

### 12.1 الهدف
توفير صفحة "السجل الطبي" للمريض تحتوي على:
1. **سجل الوصفات:** عرض `Prescription` + `PSPeRX`.
2. **سجل التحاليل والملفات الطبية:** عرض `PSPTestResult` + المرفقات.
3. **الأدوية المفضلة:** جدول جديد `PatientFavoriteMedications` (إضافة/حذف).
4. **قائمة مقدمي الخدمة الطبية:** العيادة الداعية، الصيدليات المختارة، مع إمكانية إضافة/حذف.
5. **مشاركة السجل الطبي:** إمكانية مشاركة السجل كله أو بعضه مع عيادة عند الحجز.

### 12.2 المكونات المطلوبة
- صفحة جديدة `MedicalRecordPage.razor` (في `Shared.UI`).
- زر في القائمة الجانبية (MAUI) أو في `Dashboard` (Quick Action).
- Endpoints جديدة في `MedicalRecordController`.


### 12.3 الحالة الحالية
- ⏳ لم يبدأ.
- **يُوثَّق بشكل منفصل** في `13-MEDICAL-RECORD.md`.


### 12.4 منطق الصرف الجزئي (`ConfirmDispense`)
- الـ Endpoint `POST /api/dispense/confirm` أصبح يستقبل `List<int> DispensationItemIDs`.
- إذا تم تمرير IDs محددة → يتم صرفها فقط وتصبح حالة التوكن `PARTIALLY_DISPENSED`.
- إذا تم صرف كل الأدوية → تصبح الحالة `FULLY_DISPENSED`.
- يتم حساب السعر لكل دواء على حدة (بناءً على `PharmaCompanyMedication`).
- يتم منح النقاط (ActivityTypeID = 12 أو 13) **لكل دواء يُصرف** (Idempotency مضمون).

### 12.5 نظام النقاط (Points Integration)
- تم إضافة نشاطين جديدين: `DISPENSATION_ITEM_COMPLETED = 12` و `DISPENSATION_ITEM_REFILL_COMPLETED = 13`.
- يتم منح النقاط عند صرف كل `DispensationItem` على حدة (وليس للتوكن ككل).
- النشاط القديم (`DISPENSATION_COMPLETED = 4`) يتم منحه فقط عند اكتمال صرف كل الأدوية (`FULLY_DISPENSED`).

### 12.6 واجهة العيادة (`CaseManagement`)
- تم إنشاء `CaseManagementPage` (تتكون من 4 تبويبات: ملف المريض، كتابة الوصفة، خطة الصرف، السجل).
- `PrescriptionController` تم تزويده بـ 3 Endpoints جديدة لدعم الواجهة.
- `CreatePrescriptionAsync` يفصل بين `SupportedItems` (من `PhaseMedication`) و `UnsupportedItems` (أدوية عادية).

---
### 12.7 إنشاء PSPeRX تلقائياً عند الاشتراك عبر QR (ClinicProgramReferral)

#### المشكلة الحالية
عند اشتراك المريض عبر كود QR الثابت للعيادة (`ClinicProgramReferral`)، يتم إنشاء `PSPPatient` و `PSPParticipation`، ولكن **لا يتم إنشاء `PSPeRX`**. هذا يعني أن المريض لا يستطيع توليد توكن صرف (لأن النظام يمنع الصرف بدون وصفة).

#### الحل المطلوب
عند نجاح الاشتراك عبر `HandleClinicReferralEntry` في `PspController.cs`، يجب إضافة المنطق التالي (بعد إنشاء `PSPPatient` وقبل إرجاع النتيجة):

```csharp
// ⭐ إنشاء PSPeRX تلقائياً للمشترك الجديد
var programMedications = await _dbFactory.ExecuteReadOnlyAsync(async ctx => {
    var db = (DbContext)ctx;
    return await db.Set<PSPProgramMedication>()
        .AsNoTracking()
        .Where(pm => pm.ProgramID == programId)
        .ToListAsync();
});

if (programMedications.Any())
{
    var newERx = new PSPeRX
    {
        ERxCode = $"PSP-ERX-{DateTime.Now:yyyyMMdd}-{Guid.NewGuid().ToString("N").Substring(0, 6).ToUpper()}",
        CaseID = newCaseId,
        DoctorID = referringDoctorId ?? 0,
        ProgramID = programId,
        ClinicID = clinicId,
        MedicationID = null,
        Dosage = "حسب إرشادات البرنامج",
        Frequency = "حسب إرشادات البرنامج",
        TotalQuantity = programMedications.Sum(pm => pm.MaxQuantityPerPatient ?? 1),
        Status = "ACTIVE",
        IsActive = true,
        PrescriptionDate = DateTime.UtcNow,
        Notes = "تم إنشاؤها تلقائياً عند الاشتراك عبر QR"
    };
    // حفظ الوصفة + PSPeRXItems
}
```

## 📌 الجزء الحادي عشر: Roadmap + روابط

### 11.1 Roadmap المُتبقي

|# | المهمة | الأولوية | الحالة|
|---|---|---|---|
|1 | إكمال Patient Mobile (Token) | 🔴 | ✅ مكتمل|
|2 | حل مشكلة POST api/psp/entry (ربط الدعوة) | 🔴 | ✅ مكتمل|
|3 | MyInvitationsPage (سجل الدعوات) | 🟠 | ✅ مكتمل (للمندوبين)|
|4 | تعديل GetMyDoctors (USED فقط) | 🟠 | ⏳ مؤجل (13-MEDICAL-RECORD)|
|5 | حذف programs-temp | 🟠 | ✅ مكتمل|
|6 | حذف Unsubscribe المكرر | 🟠 | ✅ مكتمل|
|7 | ربط PharmaciesCount | 🟡 | ❌ مفتوح|
|8 | PSPStep3_RequiredTests.razor (UI) | 🟠 | ❌ مفتوح|
|9 | ربط PROGRAM_COMPLETED | 🟠 | ⏸️ مؤجل (نقاط)|
|10 | ربط LAB_TEST_UPLOADED | 🟠 | ✅ منفذ — يحتاج مراجعة/اختبار|
|11 | تحسين PSPEnrollmentService → UseCase | 🟡 | ❌ مفتوح|
|12 | ⭐ إنشاء PSPeRX تلقائياً عند الاشتراك عبر QR (ClinicProgramReferral) | 🔴 | ❌ لم يبدأ (متبقي حاسم — انظر 12.7)|
|13 | ⭐ Medical Record (السجل الطبي) | 🟠 | ⏳ انظر 13-MEDICAL-RECORD|
|14 | ⭐ منع الصرف بدون وصفة (ERxID = NULL) | 🔴 | ✅ تم الإصلاح|
|15 | ⭐ Idempotency Check لتوليد التوكنات | 🔴 | ✅ تم الإصلاح|
|16 | ⭐ حساب الأسعار (UnitPrice, PatientPayment, PSPCoverage) | 🔴 | ✅ تم الإصلاح|
|17 | ⭐ PhaseStartDate / PhaseEndDate (JoinDate fallback) | 🟠 | ✅ تم الإصلاح|
|18 | ⭐ مفاتيح ترجمة ناقصة (SHARED.PSP_DETAIL.*) | 🟡 | ✅ تمت الإضافة|
| 19 | ⭐ الصرف الجزئي (Partial Dispense) — Backend | 🔴 | ✅ مكتمل |
| 20 | ⭐ تأكيد الاستلام (PARTIALLY_DISPENSED + FULLY_DISPENSED) | 🔴 | ✅ مكتمل |
| 21 | ⭐ ValidateToken — ProgramId + Items PENDING | 🔴 | ✅ مكتمل |
| 22 | ⭐ ScanTokenPage.xaml (MAUI) — Items + Checkbox | 🔴 | ✅ مكتمل |
| 23 | ⭐ PharmacyScanTokenPage.razor (PWA) — Items + Checkbox | 🟠 | ✅ مكتمل |
| 24 | ⭐ PharmacyGateway — تمرير ProgramId | 🟠 | ✅ مكتمل |
| 25 | ⭐ CalculateTotalEstimate — تنسيق N2 | 🟡 | ✅ مكتمل |
| 26 | ⭐ MedicineGuidePage — عرض TokenStatus + تأكيد الاستلام | 🔴 | ✅ مكتمل |
| 27 | ⭐ PspOverviewTab — عرض TokenStatus + تأكيد الاستلام | 🔴 | ✅ مكتمل |

### 11.2 الاعتمادات

- **`POST api/psp/entry`** — مستقل.
- **Patient Mobile** — يحتاج Token Flow.
- **`PSPStep3_RequiredTests`** — يحتاج Tests System (موجود في API).

### 11.3 روابط ذات صلة

- [00 — MASTER-INDEX](./00-MASTER-INDEX.md)
- [00B — PROJECT-BACKLOG](./00B-PROJECT-BACKLOG.md)
- [01 — ARCHITECTURE](./01-ARCHITECTURE.md)
- [02 — IDENTITY](./02-IDENTITY.md)
- [03 — MENUS](./03-MENUS.md)
- [04 — TRANSLATION](./04-TRANSLATION.md)
- [06 — POINTS](./06-POINTS.md)
- [07 — REPORTS](./07-REPORTS.md)
- [09 — API-GUIDE](./09-API-GUIDE.md)
- [10 — UI-STYLE-GUIDE](./10-UI-STYLE-GUIDE.md)
- [11 — PAGE-CREATION](./11-PAGE-CREATION.md)

### 11.4 سجل التغييرات

| الإصدار | التاريخ | التغييرات |
|:---:|:---|:---|
| **1.0** | **18 يوليو 2026** | الإصدار الأولي — `07-psp-system.md` |
| **1.0** | **أكتوبر 2026** | الإصدار الأولي — `USERS STEP FLOW` |
| **2.0** | **17 أكتوبر 2026** | **`05-PSP` v2.0** — دمج `07` + User Flow + Tests System + Phase System + Points Integration 
| **3.0** | **8 ديسمبر 2026** | **`05-PSP` v3.0 (Multi-Medication & Partial Dispense)** — إضافة جدول `PSPDispensationItems`، تعديل الكيانات (`PSPeRX`, `PSPeRXItem`, `PSPDispensation`) لدعم تعدد الأدوية والمراحل، إعادة كتابة `GenerateDispensationTokenHandler` لدعم حالة وجود/عدم وجود `PSPeRX`، تعديل `ConfirmDispense` لدعم الصرف الجزئي (Partial) والنقاط لكل دواء (ActivityTypeIDs 12, 13)، وإضافة `CaseManagementPage` (واجهة العيادة). ||
| 3.1 | 16 ديسمبر 2026 | تحديثات الجلسة: دعم الصرف الجزئي (PSPDispensationItems + ConfirmDispensationHandler)، نقاط لكل DispensationItem (ActivityTypeIDs 12, 13)، ValidateToken مع ProgramId + Items PENDING، ConfirmReceipt مع PARTIALLY_DISPENSED، EnsureERxExistsForNewPatientAsync، إعادة كتابة GenerateDispensationTokenHandler (Idempotency + حساب الأسعار)، تحديث MedicineGuidePage + PspOverviewTab (TokenStatus + تأكيد الاستلام)، تحديث ScanTokenPage.xaml (MAUI — Items + Checkbox)، تحديث PharmacyScanTokenPage.razor (PWA — Items + Checkbox)، تمرير ProgramId من PharmacyGateway، إضافة مفاتيح ترجمة ناقصة. |

**© 2026 RubikCare — للاستخدام الداخلي**

**نهاية الوثيقة ✅**
```
