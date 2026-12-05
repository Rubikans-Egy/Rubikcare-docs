# 📘 Notification Center — التوثيق الشامل v2.1

**الإصدار:** 2.1  
**التاريخ:** 2026-12-05  
**الحالة:** ✅ موثق بالكامل — مع تحديد ما لم يُختبر  
**الجمهور:** فريق التطوير + AI Assistants  
**المرجع الإلزامي:** يُقرأ قبل أي تطوير في Notification Center

---

## 📋 جدول التحديثات في v2.1

| # | التغيير | التأثير |
|---|---------|---------|
| 1 | ❌ **حذف `CronExpression`** واستبداله بـ **`CampaignRecurrenceType`** | Schema + UI + Services |
| 2 | ✅ إضافة **`ScheduleCalculator`** — بديل `Cronos` | Infrastructure |
| 3 | ✅ إصلاح **`TargetResolverService`** — إضافة branches لكل `TargetType` | Infrastructure |
| 4 | ✅ إصلاح **`GenerateCronExpression`** → إزالتها بالكامل | UI |
| 5 | ✅ إصلاح **`Activate`** — `NextRunAt` من `ScheduleCalculator` | API |
| 6 | ✅ إصلاح **`Delete`** — حذف `Notifications` و `Runs` و `Filters` قبل الـ Campaign | API |
| 7 | ⚠️ **تصحيح `CampaignStatus`** — `Draft=1, Active=2, Paused=3, Completed=4` (مش 0-3) | الوثيقة القديمة كانت غلط |
| 8 | ⚠️ **تصحيح `CampaignTargetType`** — `ALL = 99` (مش 5)، والأسماء CAPS | الوثيقة القديمة كانت غلط |
| 9 | ❌ **`PreviewAudience` 404** — لسه محتاج إصلاح | UI ↔ API mismatch |

---

## 📋 جدول المحتويات

1. [نظرة عامة](#1-نظرة-عامة)
2. [البنية المعمارية](#2-البنية-المعمارية)
3. [قاعدة البيانات](#3-قاعدة-البيانات)
4. [الـ Entities](#4-الـ-entities)
5. [الـ DTOs](#5-الـ-dtos)
6. [الـ Controllers والـ Endpoints](#6-الـ-controllers-والـ-endpoints)
7. [الـ Services](#7-الـ-services)
8. [الـ UI Components](#8-الـ-ui-components)
9. [Use Cases](#9-use-cases)
10. [Error Handling Patterns](#10-error-handling-patterns)
11. [Testing Checklist](#11-testing-checklist)
12. [Lessons Learned](#12-lessons-learned)
13. [Troubleshooting Playbook](#13-troubleshooting-playbook)
14. [Change Log + Next Steps](#14-change-log--next-steps)

---

## 1. نظرة عامة

### 1.1 ما هو Notification Center؟

**Notification Center** هو نظام متكامل لإدارة الإشعارات في منصة RubikCare (منصة إدارة برامج دعم المرضى PSP). يتيح للمسؤولين:

- 📝 إنشاء **قوالب إشعارات** (Templates) قابلة لإعادة الاستخدام
- 📢 إنشاء **حملات إشعارات** (Campaigns) يدوية أو مجدولة
- ⚡ إنشاء **إشعارات تلقائية** (Triggers) تستجيب لأحداث النظام
- 📊 متابعة **إحصائيات التنفيذ** (Runs & Analytics)
- 🔔 إدارة **الإشعارات الفردية** (In-App / Push / Web Push)

### 1.2 الطبقات الثلاث (Three Layers)
┌─────────────────────────────────────────────────────────────┐
│ Layer 1: Notification Delivery (توصيل الإشعارات) │
│ - INotificationService → FCM Push (Firebase) │
│ - WebPushSenderService → Web Push (PWA) │
│ - IMyNotificationService → In-App (DB: Notifications) │
│ - NotificationsController → إدارة DeviceTokens + جلب │
└──────────────────────────┬──────────────────────────────────┘
│
┌──────────────────────────▼──────────────────────────────────┐
│ Layer 2: Notification Orchestration (تنسيق الحملات) │
│ - NotificationTemplatesController → CRUD Templates │
│ - NotificationCampaignsController → CRUD + Activate/Pause │
│ - NotificationTriggersController → CRUD + Toggle │
│ - NotificationCampaignRunsController → Runs + Stats │
│ - NotificationLookupsController → Areas/Specialties/... │
│ - NotificationAudienceController → Preview Audience 🆕 │
└──────────────────────────┬──────────────────────────────────┘
│
┌──────────────────────────▼──────────────────────────────────┐
│ Layer 3: Notification Execution (تنفيذ الحملات) │
│ - CampaignExecutionService → ينفذ الحملة │
│ - TargetResolverService → يحدد الجمهور │
│ - TemplateRendererService → يستبدل Placeholders │
│ - ScheduleCalculator → يحسب NextRunAt 🆕 │
│ - CampaignSchedulerJob → Background Job (Hangfire) │
└─────────────────────────────────────────────────────────────┘

text

### 1.3 المستخدمون المستهدفون

| نوع المستخدم | OrganizationType | الصلاحيات |
|-------------|------------------|-----------|
| **Platform Admin** (RubikCare) | 1 | يرى كل الحملات والقوالب |
| **Pharma Company** | 2 | يرى حملاته وبرامجه فقط |
| **Pharmacy** | 3 | يرى حملات الصيدليات فقط |
| **Clinic** | 4 | يرى حملات العيادات فقط |

### 1.4 End-to-End Flow (الجديد — بدون Cron)
1️⃣ إنشاء قالب (Template)
└─ NotificationTemplatesController → NotificationTemplates table

2️⃣ إنشاء حملة (Campaign) أو Trigger
└─ NotificationCampaignsController / NotificationTriggersController

3️⃣ تحديد الجدولة (Schedule)
├─ Once → StartDate (مرة واحدة)
├─ Daily → ScheduleTime (كل يوم)
├─ Weekly → ScheduleTime + RecurrenceDaysOfWeek
└─ Monthly → ScheduleTime + RecurrenceDayOfMonth (null = آخر يوم)

4️⃣ تفعيل (Activate)
└─ POST /api/notification-campaigns/{id}/activate
→ Status = Active (2)
→ ScheduleCalculator.CalculateNextRun() → NextRunAt

5️⃣ تنفيذ (Execution)
├─ Manual: Run Now → CampaignExecutionService.ExecuteAsync()
└─ Scheduled: CampaignSchedulerJob → يفحص NextRunAt <= UtcNow كل دقيقة

6️⃣ تحديد الجمهور (Target Resolution)
└─ TargetResolverService.ResolveAudienceAsync()
→ يرجع قائمة UserProfiles حسب TargetType + FilterType

7️⃣ Rendering (Template Render)
└─ TemplateRendererService.Render() → يستبدل {Placeholders}

8️⃣ التوصيل (Delivery)
├─ FCM Push → FirebaseNotificationService
├─ Web Push → WebPushSenderService
└─ In-App → NotificationService (DB)

9️⃣ التسجيل (Logging)
└─ NotificationCampaignRuns (Run record) + NotificationTriggerLogs

🔟 الجدولة التالية (Next Run)
└─ ScheduleCalculator.CalculateNextRun() → NextRunAt الجديد
(أو Status = Completed لو مفيش)

text

---

## 2. البنية المعمارية

### 2.1 Clean Architecture
┌─────────────────────────────────────────────────┐
│ Presentation Layer (Blazor Server) │
│ Rubikcare.Web │
└──────────────────┬──────────────────────────────┘
│ HTTP/JSON
┌──────────────────▼──────────────────────────────┐
│ API Layer (ASP.NET Core) │
│ Api.Web │
└──────────────────┬──────────────────────────────┘
│
┌──────────────────▼──────────────────────────────┐
│ Application Layer (DTOs, Interfaces) │
│ RubikCare.Application │
└──────────────────┬──────────────────────────────┘
│
┌──────────────────▼──────────────────────────────┐
│ Domain Layer (Entities, Enums) │
│ RubikCare.Domain │
└──────────────────┬──────────────────────────────┘
│
┌──────────────────▼──────────────────────────────┐
│ Infrastructure Layer (EF Core, Services) │
│ RubikCare.Infrastructure │
└─────────────────────────────────────────────────┘

text

### 2.2 Folder Structure
Rubikcare.Full.Migration/
├── RubikCare.Domain/
│ ├── Entities/Notifications/
│ │ ├── NotificationTemplate.cs
│ │ ├── NotificationCampaign.cs ← ⚠️ تعديل v2.1
│ │ ├── NotificationCampaignRun.cs
│ │ ├── NotificationTrigger.cs
│ │ ├── NotificationTriggerLog.cs
│ │ └── CampaignTargetFilter.cs
│ └── Enums/
│ ├── CampaignType.cs
│ ├── CampaignStatus.cs ← ⚠️ Draft=1, Active=2, Paused=3, Completed=4
│ ├── CampaignTargetType.cs ← ⚠️ PATIENT=1, ..., ALL=99
│ ├── CampaignFilterType.cs
│ ├── CampaignRecurrenceType.cs ← 🆕 Once=0, Daily=1, Weekly=2, Monthly=3
│ ├── TriggerType.cs
│ └── TriggerLogStatus.cs
│
├── RubikCare.Application/
│ ├── DTOs/Notification/
│ │ ├── CreateTemplateDto.cs
│ │ ├── CreateCampaignDto.cs ← ⚠️ تعديل v2.1
│ │ ├── UpdateCampaignDto.cs ← ⚠️ تعديل v2.1
│ │ ├── CampaignDetailDto.cs ← ⚠️ تعديل v2.1
│ │ ├── CampaignListDto.cs
│ │ ├── CreateTriggerDto.cs
│ │ ├── CampaignTargetFilterDto.cs
│ │ └── PreviewAudienceDto.cs
│ └── Interfaces/
│ ├── INotificationService.cs (Push — FCM)
│ ├── IMyNotificationService.cs (In-App)
│ └── Notification/
│ ├── ICampaignExecutionService.cs
│ ├── ITargetResolverService.cs
│ ├── ITemplateRendererService.cs
│ └── IScheduleCalculator.cs ← 🆕
│
├── RubikCare.Infrastructure/
│ ├── Data/BusinessDbContext.cs ← ⚠️ تعديل v2.1
│ ├── Persistence/Configurations/
│ │ └── NotificationCampaignConfiguration.cs ← ⚠️ تعديل v2.1
│ ├── Services/
│ │ ├── FirebaseNotificationService.cs (FCM)
│ │ ├── NotificationService.cs (In-App, IMyNotificationService)
│ │ └── Notifications/
│ │ ├── CampaignExecutionService.cs
│ │ ├── TargetResolverService.cs ← ⚠️ تعديل v2.1
│ │ ├── TemplateRendererService.cs
│ │ └── ScheduleCalculator.cs ← 🆕
│ ├── Jobs/Notification/
│ │ ├── CampaignSchedulerJob.cs ← ⚠️ تعديل v2.1
│ │ ├── TriggerPollingJob.cs
│ │ └── EducationalReminderJob.cs
│ └── Migrations/
│ └── 20261204131928_ReplaceCronWithRecurrenceFields.cs ← 🆕
│
├── Api.Web/
│ ├── Controllers/
│ │ ├── NotificationsController.cs (Individual Notifications)
│ │ └── Notifications/
│ │ ├── NotificationAudienceController.cs
│ │ ├── NotificationCampaignRunsController.cs
│ │ ├── NotificationCampaignsController.cs ← ⚠️ تعديل v2.1
│ │ ├── NotificationLookupsController.cs
│ │ ├── NotificationTemplatesController.cs
│ │ └── NotificationTriggersController.cs
│ └── Services/
│ └── WebPushSenderService.cs
│
├── Rubikcare.Web/
│ ├── Components/Pages/Admin/Notifications/
│ │ ├── NotificationHub.razor
│ │ └── Components/
│ │ ├── CampaignWizardComponent.razor ← ⚠️ تعديل v2.1
│ │ ├── TriggerWizardComponent.razor
│ │ ├── TemplatesTab.razor
│ │ ├── TriggersTab.razor
│ │ └── RunsTab.razor
│ └── Data/Services/
│ └── NotificationHubClientService.cs
│
└── RubikCare.Tests/
└── Architecture Tests (33 اختبار)

text

### 2.3 Communication Flow
Blazor UI → NotificationHubClientService → HttpClient → API Controller
↓
BusinessDbContext
↓
SQL Server (RubikCare_Dev_V2)

text

### 2.4 Authentication & Tenant Isolation

- **JWT Token** يُرسل في Header: `Authorization: Bearer {token}`
- **X-Organization-Id** Header لتحديد المنظمة الحالية
- **Tenant Isolation**: كل مستخدم يرى بيانات منظومته فقط (عبر `ICurrentTenantService`)
- **Platform Admin** يرى كل البيانات

---

## 3. قاعدة البيانات

### 3.1 معلومات الاتصال
Server: 161.97.105.83\RUBICKCARE
Database: RubikCare_Dev_V2

text

### 3.2 الجداول الرئيسية

#### 3.2.1 NotificationTemplates

```sql
CREATE TABLE NotificationTemplates (
    TemplateID              INT IDENTITY(1,1) PRIMARY KEY,
    Code                    NVARCHAR(100) NOT NULL UNIQUE,
    Name                    NVARCHAR(200) NOT NULL,
    Category                NVARCHAR(50) NOT NULL DEFAULT 'SYSTEM',
    SubCategory             NVARCHAR(50),
    Scope                   NVARCHAR(20) NOT NULL DEFAULT 'ORGANIZATION',
    Priority                INT NOT NULL DEFAULT 3,
    ExpiryDays              INT NULL,
    RequiresAcknowledgment  BIT NOT NULL DEFAULT 0,
    MedicalDisclaimer       NVARCHAR(1000),
    ProgramId               INT NULL FK → PSPPrograms,
    TitleAr                 NVARCHAR(200) NOT NULL,
    TitleEn                 NVARCHAR(200) NOT NULL,
    BodyAr                  NVARCHAR(1000) NOT NULL,
    BodyEn                  NVARCHAR(1000) NOT NULL,
    DefaultUrl              NVARCHAR(500),
    DefaultActionType       NVARCHAR(50),
    PlaceholdersJson        NVARCHAR(MAX),
    OwnerType               NVARCHAR(30) NOT NULL DEFAULT 'SYSTEM',
    OwnerID                 INT NULL,
    AllowedChannels         NVARCHAR(100),
    AllowedOrgTypes         NVARCHAR(100),
    IsActive                BIT NOT NULL DEFAULT 1,
    CreatedDate             DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    CreatedBy               NVARCHAR(450),
    CreatedByOrgType        INT NULL,
    ModifiedDate            DATETIME2 NULL
);

-- Indexes
CREATE UNIQUE INDEX IX_NotificationTemplates_Code ON NotificationTemplates(Code);
CREATE INDEX IX_NotificationTemplates_IsActive ON NotificationTemplates(IsActive);
CREATE INDEX IX_NotificationTemplates_ProgramId ON NotificationTemplates(ProgramId);
CREATE INDEX IX_NotificationTemplates_OwnerType_OwnerID ON NotificationTemplates(OwnerType, OwnerID);
3.2.2 NotificationCampaigns (مُحدّث v2.1)
sql
CREATE TABLE NotificationCampaigns (
    Id                  INT IDENTITY(1,1) PRIMARY KEY,
    Name                NVARCHAR(200) NOT NULL,
    Description         NVARCHAR(1000),
    CampaignType        INT NOT NULL,           -- 1=Manual, 2=Triggered
    SourceType          INT NOT NULL,           -- 1=PSP
    ProgramId           INT NULL FK → PSPPrograms,
    TargetType          INT NOT NULL,           -- 1=PATIENT, 2=PHARMACY, ..., 99=ALL
    FilterType          INT NOT NULL,           -- 1=All, 2=ByAreas, ...
    TemplateId          INT NOT NULL FK → NotificationTemplates,
    Status              INT NOT NULL DEFAULT 1, -- 1=Draft, 2=Active, 3=Paused, 4=Completed
    OwnerOrganizationId INT NOT NULL,
    CreatedDate         DATETIME2 NOT NULL,
    LastModifiedDate    DATETIME2 NULL,
    
    -- ═══ الجدولة الجديدة (بديل CronExpression) ═══
    RecurrenceType          INT NOT NULL DEFAULT 0,  -- 0=Once, 1=Daily, 2=Weekly, 3=Monthly
    ScheduleTime            TIME NULL,               -- الوقت (UTC) — للـ Daily/Weekly/Monthly
    RecurrenceDaysOfWeek    NVARCHAR(20) NULL,       -- "0,2,4" (Cronos: 0=Sunday..6=Saturday) — للـ Weekly
    RecurrenceDayOfMonth    INT NULL,                -- 1-31 أو NULL = آخر يوم — للـ Monthly
    
    -- ═══ الجدولة الأساسية ═══
    StartDate           DATETIME2 NULL,          -- إلزامي لـ Once
    EndDate             DATETIME2 NULL,          -- اختياري
    NextRunAt           DATETIME2 NULL           -- يحسبه ScheduleCalculator
);

-- Indexes
CREATE INDEX IX_NotificationCampaigns_ProgramId ON NotificationCampaigns(ProgramId);
CREATE INDEX IX_NotificationCampaigns_Status ON NotificationCampaigns(Status);
CREATE INDEX IX_NotificationCampaigns_TemplateId ON NotificationCampaigns(TemplateId);
CREATE INDEX IX_NotificationCampaigns_NextRunAt ON NotificationCampaigns(NextRunAt);
⚠️ ملاحظات:

❌ CronExpression اتشال نهائياً في 20261204131928_ReplaceCronWithRecurrenceFields

⚠️ TriggerType موجود في الـ Entity لكنه [NotMapped] — مش column في الجدول

✅ RecurrenceType هو الـ enum الجديد CampaignRecurrenceType

3.2.3 NotificationCampaignRuns
sql
CREATE TABLE NotificationCampaignRuns (
    RunID               INT IDENTITY(1,1) PRIMARY KEY,
    CampaignID          INT NOT NULL FK → NotificationCampaigns,
    RunAt               DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    TargetCount         INT NOT NULL DEFAULT 0,
    SentCount           INT NOT NULL DEFAULT 0,
    FailedCount         INT NOT NULL DEFAULT 0,
    Status              NVARCHAR(30) NOT NULL DEFAULT 'PENDING',  -- PENDING/RUNNING/SUCCESS/FAILED/PARTIAL
    ErrorsJson          NVARCHAR(MAX),
    DurationMs          INT NULL,
    TriggerEventJson    NVARCHAR(MAX)
);

-- Indexes
CREATE INDEX IX_NotificationCampaignRuns_CampaignID ON NotificationCampaignRuns(CampaignID);
CREATE INDEX IX_NotificationCampaignRuns_RunAt ON NotificationCampaignRuns(RunAt);
CREATE INDEX IX_NotificationCampaignRuns_Status ON NotificationCampaignRuns(Status);
3.2.4 NotificationTriggers
sql
CREATE TABLE NotificationTriggers (
    Id                  INT IDENTITY(1,1) PRIMARY KEY,
    ProgramId           INT NOT NULL FK → PSPPrograms,
    TriggerType         INT NOT NULL,           -- 1=PatientInvited, 2=Enrolled, ...
    TemplateId          INT NOT NULL FK → NotificationTemplates,
    TargetType          INT NOT NULL,
    FilterType          INT NOT NULL,
    IsActive            BIT NOT NULL DEFAULT 1,
    OwnerOrganizationId INT NOT NULL,
    CreatedDate         DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    LastModifiedDate    DATETIME2 NULL
);

-- Indexes
CREATE INDEX IX_NotificationTriggers_ProgramId ON NotificationTriggers(ProgramId);
CREATE INDEX IX_NotificationTriggers_TemplateId ON NotificationTriggers(TemplateId);
3.2.5 NotificationTriggerLogs
sql
CREATE TABLE NotificationTriggerLogs (
    Id                  INT IDENTITY(1,1) PRIMARY KEY,
    TriggerId           INT NOT NULL FK → NotificationTriggers,
    TargetUserId        INT NOT NULL,           -- ⚠️ NOT NULL
    TargetUserType      NVARCHAR(50) NOT NULL,  -- ⚠️ string(50) NOT NULL
    Status              INT NOT NULL,           -- 0=Pending, 1=Sent, 2=Failed
    TriggeredDate       DATETIME2 NOT NULL,
    SentDate            DATETIME2 NULL,
    ErrorMessage        NVARCHAR(1000)
);

-- Indexes
CREATE INDEX IX_NotificationTriggerLogs_TargetUserId ON NotificationTriggerLogs(TargetUserId);
CREATE INDEX IX_NotificationTriggerLogs_TriggerId ON NotificationTriggerLogs(TriggerId);
3.2.6 CampaignTargetFilters
sql
CREATE TABLE CampaignTargetFilters (
    Id                      INT IDENTITY(1,1) PRIMARY KEY,
    CampaignId              INT NULL FK → NotificationCampaigns,
    NotificationTriggerId   INT NULL FK → NotificationTriggers,
    FilterCategory          NVARCHAR(50) NOT NULL,  -- "AreaId", "SpecialtyId", "ClinicId", "UserId"
    FilterValue             NVARCHAR(100) NOT NULL
);
⚠️ ملاحظة: CampaignId و NotificationTriggerId الاتنين nullable — مفيش CHECK constraint يمنع إن الاتنين يكونوا null أو مليانين. (TODO: إضافة CHECK constraint).

3.2.7 Notifications (In-App)
sql
CREATE TABLE Notifications (
    NotificationID      INT IDENTITY(1,1) PRIMARY KEY,
    UserProfileID       INT NOT NULL,
    Type                NVARCHAR(50) NULL,
    Title               NVARCHAR(200) NOT NULL,
    Message             NVARCHAR(1000) NOT NULL,
    Url                 NVARCHAR(500) NULL,
    ActionType          NVARCHAR(50) NULL,
    IsRead              BIT NOT NULL DEFAULT 0,
    IsSent              BIT NOT NULL DEFAULT 0,
    CreatedDate         DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    CampaignRunID       INT NULL FK → NotificationCampaignRuns,  -- ⚠️ مهم للحذف
    TemplateID          INT NULL
);
3.2.8 DeviceTokens
sql
CREATE TABLE DeviceTokens (
    DeviceTokenID       INT IDENTITY(1,1) PRIMARY KEY,
    UserProfileID       INT NOT NULL,
    Token               NVARCHAR(500) NOT NULL,
    Platform            NVARCHAR(50) NOT NULL,  -- Android, iOS, Web
    IsActive            BIT NOT NULL DEFAULT 1,
    CreatedDate         DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    LastUsedDate        DATETIME2 NULL
);
<!-- TODO: Verify from code — الحقول الفعلية لجدول DeviceTokens -->
3.3 العلاقات (Relationships)
text
NotificationTemplates 1───N NotificationCampaigns
NotificationTemplates 1───N NotificationTriggers
NotificationCampaigns 1───N NotificationCampaignRuns
NotificationCampaigns 1───N CampaignTargetFilters
NotificationTriggers  1───N NotificationTriggerLogs
NotificationTriggers  1───N CampaignTargetFilters
NotificationCampaignRuns 1───N Notifications  ⚠️ (CASCADE DELETE مطلوب)
PSPPrograms         1───N NotificationCampaigns
PSPPrograms         1───N NotificationTriggers
UserProfiles        1───N Notifications
UserProfiles        1───N DeviceTokens
4. الـ Entities
4.1 NotificationTemplate.cs
csharp
[Table("NotificationTemplates")]
public class NotificationTemplate
{
    [Key] public int TemplateID { get; set; }
    [Required][MaxLength(100)] public string Code { get; set; }
    [Required][MaxLength(200)] public string Name { get; set; }
    public int? ProgramId { get; set; }
    [MaxLength(50)] public string Category { get; set; } = "SYSTEM";
    [Required][MaxLength(200)] public string TitleAr { get; set; }
    [Required][MaxLength(200)] public string TitleEn { get; set; }
    [Required][MaxLength(1000)] public string BodyAr { get; set; }
    [Required][MaxLength(1000)] public string BodyEn { get; set; }
    [MaxLength(500)] public string? DefaultUrl { get; set; }
    [MaxLength(50)] public string? DefaultActionType { get; set; }
    public string? PlaceholdersJson { get; set; }
    [Required][MaxLength(30)] public string OwnerType { get; set; } = "SYSTEM";
    public int? OwnerID { get; set; }
    [MaxLength(100)] public string? AllowedChannels { get; set; }
    public bool IsActive { get; set; } = true;
    public DateTime CreatedDate { get; set; } = DateTime.UtcNow;
    [MaxLength(450)] public string? CreatedBy { get; set; }
    public DateTime? ModifiedDate { get; set; }
    [MaxLength(50)] public string? SubCategory { get; set; }
    [MaxLength(20)] public string Scope { get; set; } = "ORGANIZATION";
    [MaxLength(100)] public string? AllowedOrgTypes { get; set; }
    public int Priority { get; set; } = 3;
    public int? ExpiryDays { get; set; }
    public bool RequiresAcknowledgment { get; set; }
    [MaxLength(1000)] public string? MedicalDisclaimer { get; set; }
    public int? CreatedByOrgType { get; set; }
    
    // Navigation
    public virtual PSPProgram? Program { get; set; }
    public virtual ICollection<NotificationCampaign> Campaigns { get; set; } = new List<NotificationCampaign>();
}
4.2 NotificationCampaign.cs (مُحدّث v2.1)
csharp
public class NotificationCampaign
{
    [Key] public int Id { get; set; }
    [Required][MaxLength(200)] public string Name { get; set; } = string.Empty;
    [MaxLength(1000)] public string? Description { get; set; }
    [Required] public CampaignType CampaignType { get; set; }
    [Required] public CampaignSourceType SourceType { get; set; }
    public int? ProgramId { get; set; }
    public PSPProgram? Program { get; set; }
    [Required] public CampaignTargetType TargetType { get; set; }
    [Required] public CampaignFilterType FilterType { get; set; }
    [Required] public int TemplateId { get; set; }
    public NotificationTemplate Template { get; set; } = null!;
    [NotMapped] public TriggerType? TriggerType { get; set; }
    [Required] public CampaignStatus Status { get; set; } = CampaignStatus.Draft;
    [Required] public int OwnerOrganizationId { get; set; }
    public DateTime CreatedDate { get; set; } = DateTime.UtcNow;
    public DateTime? LastModifiedDate { get; set; }

    // ═══ الجدولة الجديدة (بديل CronExpression) ═══
    [Required] public CampaignRecurrenceType RecurrenceType { get; set; } = CampaignRecurrenceType.Once;
    public TimeSpan? ScheduleTime { get; set; }
    [MaxLength(20)] public string? RecurrenceDaysOfWeek { get; set; }
    public int? RecurrenceDayOfMonth { get; set; }

    // ═══ الجدولة الأساسية ═══
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public DateTime? NextRunAt { get; set; }

    // Navigation
    public ICollection<CampaignTargetFilter> TargetFilters { get; set; } = new List<CampaignTargetFilter>();
    public ICollection<NotificationCampaignRun> Runs { get; set; } = new List<NotificationCampaignRun>();
}
4.3 NotificationCampaignRun.cs
csharp
[Table("NotificationCampaignRuns")]
public class NotificationCampaignRun
{
    [Key] public int RunID { get; set; }
    public int CampaignID { get; set; }
    [ForeignKey(nameof(CampaignID))] public virtual NotificationCampaign? Campaign { get; set; }
    public DateTime RunAt { get; set; } = DateTime.UtcNow;
    public int TargetCount { get; set; } = 0;
    public int SentCount { get; set; } = 0;
    public int FailedCount { get; set; } = 0;
    [Required][MaxLength(30)] public string Status { get; set; } = "PENDING";
    public string? ErrorsJson { get; set; }
    public int? DurationMs { get; set; }
    public string? TriggerEventJson { get; set; }
}
4.4 NotificationTrigger.cs
csharp
public class NotificationTrigger
{
    [Key] public int Id { get; set; }
    [Required] public int ProgramId { get; set; }
    [ForeignKey(nameof(ProgramId))] public PSPProgram Program { get; set; } = null!;
    [Required] public TriggerType TriggerType { get; set; }
    [Required] public int TemplateId { get; set; }
    [ForeignKey(nameof(TemplateId))] public NotificationTemplate Template { get; set; } = null!;
    [Required] public CampaignTargetType TargetType { get; set; }
    [Required] public CampaignFilterType FilterType { get; set; }
    public bool IsActive { get; set; } = true;
    [Required] public int OwnerOrganizationId { get; set; }
    public DateTime CreatedDate { get; set; } = DateTime.UtcNow;
    public DateTime? LastModifiedDate { get; set; }
    public ICollection<CampaignTargetFilter> TargetFilters { get; set; } = new List<CampaignTargetFilter>();
    public ICollection<NotificationTriggerLog> Logs { get; set; } = new List<NotificationTriggerLog>();
}
4.5 NotificationTriggerLog.cs
csharp
public class NotificationTriggerLog
{
    [Key] public int Id { get; set; }
    public int TriggerId { get; set; }
    [ForeignKey(nameof(TriggerId))] public virtual NotificationTrigger? Trigger { get; set; }
    public int TargetUserId { get; set; }
    [Required][MaxLength(50)] public string TargetUserType { get; set; }
    public int Status { get; set; }
    public DateTime TriggeredDate { get; set; }
    public DateTime? SentDate { get; set; }
    [MaxLength(1000)] public string? ErrorMessage { get; set; }
}
4.6 CampaignTargetFilter.cs
csharp
[Table("CampaignTargetFilters")]
public class CampaignTargetFilter
{
    [Key] public int Id { get; set; }
    [Required] public int CampaignId { get; set; }
    [ForeignKey("CampaignId")] public virtual NotificationCampaign? Campaign { get; set; }
    public int? NotificationTriggerId { get; set; }
    [ForeignKey("NotificationTriggerId")] public virtual NotificationTrigger? NotificationTrigger { get; set; }
    [Required][MaxLength(50)] public string FilterCategory { get; set; } = string.Empty;
    [Required][MaxLength(100)] public string FilterValue { get; set; } = string.Empty;
}
4.7 Enums (مُصححة v2.1)
csharp
// ⚠️ مهم: الأسماء CAPS
public enum CampaignTargetType
{
    PATIENT = 1,
    PHARMACY = 2,
    CLINIC = 3,
    DOCTOR = 4,
    PHARMA_COMPANY = 5,
    RUBIKCARE_ADMIN = 6,
    ALL = 99
}

// ⚠️ مهم: يبدأ من 1 مش 0
public enum CampaignStatus { Draft = 1, Active = 2, Paused = 3, Completed = 4 }

public enum CampaignType { Manual = 1, Triggered = 2 }
public enum CampaignSourceType { PSP = 1 }
public enum CampaignFilterType { ALL = 1, INDIVIDUAL = 2, BY_AREAS = 3, BY_CLINICS = 4, BY_SPECIALTIES = 5 }

// 🆕 بديل CronExpression
public enum CampaignRecurrenceType
{
    Once = 0,
    Daily = 1,
    Weekly = 2,
    Monthly = 3
}

public enum TriggerType { 
    PatientInvited = 1, Enrolled = 2, MedicationDeleted = 3,
    MedicationNotTaken = 4, RepeatDispensation = 5,
    DispensationMissed = 6, DoctorVisit = 7, VisitMissed = 8
}

public enum TriggerLogStatus { Pending = 0, Sent = 1, Failed = 2 }
5. الـ DTOs
5.1 CreateCampaignDto.cs (مُحدّث v2.1)
csharp
public class CreateCampaignDto
{
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public CampaignType CampaignType { get; set; }
    public CampaignSourceType SourceType { get; set; }
    public int? ProgramId { get; set; }
    public CampaignTargetType TargetType { get; set; }
    public CampaignFilterType FilterType { get; set; }
    public int TemplateId { get; set; }
    public TriggerType? TriggerType { get; set; }

    // ═══ الجدولة الجديدة (بديل CronExpression) ═══
    public CampaignRecurrenceType RecurrenceType { get; set; } = CampaignRecurrenceType.Once;
    public TimeSpan? ScheduleTime { get; set; }
    public string? RecurrenceDaysOfWeek { get; set; }
    public int? RecurrenceDayOfMonth { get; set; }

    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }

    public List<CampaignTargetFilterDto> TargetFilters { get; set; } = new();
}
5.2 UpdateCampaignDto.cs (مُحدّث v2.1)
csharp
public class UpdateCampaignDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public CampaignType CampaignType { get; set; }
    public CampaignSourceType SourceType { get; set; }
    public int? ProgramId { get; set; }
    public CampaignTargetType TargetType { get; set; }
    public CampaignFilterType FilterType { get; set; }
    public int TemplateId { get; set; }
    public TriggerType? TriggerType { get; set; }

    // ═══ الجدولة الجديدة ═══
    public CampaignRecurrenceType RecurrenceType { get; set; } = CampaignRecurrenceType.Once;
    public TimeSpan? ScheduleTime { get; set; }
    public string? RecurrenceDaysOfWeek { get; set; }
    public int? RecurrenceDayOfMonth { get; set; }

    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public CampaignStatus Status { get; set; }

    public List<CampaignTargetFilterDto> TargetFilters { get; set; } = new();
}
5.3 CampaignDetailDto.cs (مُحدّث v2.1)
csharp
public class CampaignDetailDto
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public string? Description { get; set; }
    public CampaignType CampaignType { get; set; }
    public CampaignSourceType SourceType { get; set; }
    public int? ProgramId { get; set; }
    public string? ProgramName { get; set; }
    public CampaignTargetType TargetType { get; set; }
    public CampaignFilterType FilterType { get; set; }
    public int TemplateId { get; set; }
    public TemplateDetailDto? Template { get; set; }
    public TriggerType? TriggerType { get; set; }
    public CampaignStatus Status { get; set; }
    public int OwnerOrganizationId { get; set; }
    public DateTime CreatedDate { get; set; }
    public DateTime? LastModifiedDate { get; set; }

    // ═══ الجدولة الجديدة ═══
    public CampaignRecurrenceType RecurrenceType { get; set; }
    public TimeSpan? ScheduleTime { get; set; }
    public string? RecurrenceDaysOfWeek { get; set; }
    public int? RecurrenceDayOfMonth { get; set; }

    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public DateTime? NextRunAt { get; set; }

    public List<CampaignTargetFilterDto> TargetFilters { get; set; } = new();
    public List<CampaignRunDto> Runs { get; set; } = new();
}
5.4 CreateTriggerDto.cs
csharp
public class CreateTriggerDto
{
    public int ProgramId { get; set; }
    public TriggerType TriggerType { get; set; }
    public int TemplateId { get; set; }
    public CampaignTargetType TargetType { get; set; }
    public CampaignFilterType FilterType { get; set; }
    public List<CampaignTargetFilterDto> TargetFilters { get; set; } = new();
}
5.5 CampaignTargetFilterDto.cs
csharp
public class CampaignTargetFilterDto
{
    public string FilterCategory { get; set; } = "";
    public string FilterValue { get; set; } = "";
}
6. الـ Controllers والـ Endpoints
6.1 NotificationTemplatesController
text
GET    /api/notification-templates              → GetAll
GET    /api/notification-templates/{id}         → GetById
POST   /api/notification-templates              → Create
PUT    /api/notification-templates/{id}         → Update
DELETE /api/notification-templates/{id}         → Delete (Soft Delete)
GET    /api/notification-templates/categories/available → GetAvailableCategories
GET    /api/notification-templates/subcategories?category= → GetSubCategories
6.2 NotificationCampaignsController (مُحدّث v2.1)
text
GET    /api/notification-campaigns              → GetAll
GET    /api/notification-campaigns/{id}         → GetById
POST   /api/notification-campaigns              → Create (Draft)
PUT    /api/notification-campaigns/{id}         → Update
DELETE /api/notification-campaigns/{id}         → Delete (يحذف Notifications + Runs + Filters)
POST   /api/notification-campaigns/{id}/activate → Activate (Draft → Active)
POST   /api/notification-campaigns/{id}/pause    → Pause (Active → Paused)
POST   /api/notification-campaigns/{id}/run-now  → RunNow (تنفيذ فوري)
POST   /api/notification-campaigns/{id}/execute  → Execute (Legacy)
تعديلات v2.1:

✅ Activate بيستخدم ScheduleCalculator.CalculateNextRun() — بدل UtcNow.AddMinutes(1)

✅ Delete بيحذف Notifications و Runs و Filters قبل الـ Campaign (عشان FK constraint)

✅ Create و Update بيحفظوا RecurrenceType و ScheduleTime و RecurrenceDaysOfWeek و RecurrenceDayOfMonth

6.3 NotificationTriggersController
text
GET    /api/notification-triggers               → GetAll
GET    /api/notification-triggers/{id}          → GetById
POST   /api/notification-triggers               → Create
PUT    /api/notification-triggers/{id}          → Update
POST   /api/notification-triggers/{id}/toggle   → ToggleActive
DELETE /api/notification-triggers/{id}          → Delete
GET    /api/notification-triggers/stats         → GetStats
6.4 NotificationCampaignRunsController
text
GET    /api/notification-campaign-runs/by-campaign/{campaignId} → GetByCampaign
GET    /api/notification-campaign-runs/{id}     → GetById
GET    /api/notification-campaign-runs/stats    → GetStats
6.5 NotificationLookupsController
text
GET    /api/notification-lookups/areas          → GetAreas
GET    /api/notification-lookups/specialties    → GetSpecialties
GET    /api/notification-lookups/clinics        → GetClinics
GET    /api/notification-lookups/users?targetType=&search= → GetUsers
6.6 NotificationAudienceController 🆕
text
GET    /api/notification-audience/preview/{campaignId} → GetAudienceCount
الوصف: يرجع عدد الجمهور المستهدف لحملة معينة قبل تنفيذها.

⚠️ مشكلة معروفة: الـ NotificationHubClientService بيبعت POST /api/notification-audience/preview (بدون {campaignId}) → 404. محتاج إصلاح في v2.2.

6.7 NotificationsController (Individual Notifications)
المسار: Api.Web/Controllers/NotificationsController.cs

الوصف: Controller عام للإشعارات الفردية (In-App + Push + WebPush).

Dependencies:

csharp
private readonly IGenericService<DeviceToken> _deviceTokenService;
private readonly IGenericService<Notification> _notificationService;
private readonly INotificationService _pushNotificationService;
private readonly ILogger<NotificationsController> _logger;
private readonly IDbContextFactoryService _dbFactory;
private readonly WebPushSenderService _webPushSenderService;
Endpoints (تحتاج مراجعة):

<!-- TODO: Verify from code -->
text
GET    /api/notifications                       → GetMyNotifications
POST   /api/notifications/register-device       → RegisterDeviceToken
POST   /api/notifications/{id}/mark-read        → MarkAsRead
7. الـ Services
7.1 الطبقة 1: Delivery Layer
7.1.1 FirebaseNotificationService (FCM Push)
المسار: RubikCare.Infrastructure/Services/FirebaseNotificationService.cs

الواجهة: INotificationService

المسؤولية: إرسال Push Notifications عبر Firebase Cloud Messaging (FCM) للموبايل.

Methods:

csharp
Task SendToUserAsync(int userProfileId, string title, string message);
// ... (تحتاج مراجعة)
7.1.2 WebPushSenderService (Web Push)
المسار: Api.Web/Services/WebPushSenderService.cs

المسؤولية: إرسال Web Push Notifications للمتصفح (PWA).

Method:

csharp
public async Task SendToUserAsync(int userProfileId, string title, string message, string? targetUrl = null)
7.1.3 NotificationService (In-App Notifications)
المسار: RubikCare.Infrastructure/Services/NotificationService.cs

الواجهة: IMyNotificationService

المسؤولية: إدارة الإشعارات الفردية داخل التطبيق (تُحفظ في جدول Notifications).

Methods:

csharp
Task<int> GetUnreadCountAsync(int userProfileId);
Task<List<NotificationDto>> GetRecentAsync(int userProfileId, int count = 10);
Task MarkAsReadAsync(int notificationId);
⚠️ ملاحظة: اسم IMyNotificationService فيه "My" — لتمييزه عن INotificationService (الـ Push). مهم جداً ما يحصلش لبس بين الاتنين.

7.2 الطبقة 2: Orchestration Layer
7.2.1 CampaignExecutionService
المسار: RubikCare.Infrastructure/Services/Notifications/CampaignExecutionService.cs

الواجهة: ICampaignExecutionService

المسؤولية: تنفيذ الحملة فعلياً.

Flow:

text
1. جلب الحملة + Template (Include)
2. التحقق من Status == Active
3. TargetResolverService.ResolveAudienceAsync() → قائمة UserProfiles
4. لكل User:
   a. TemplateRendererService.Render(template, user) → نص مخصص
   b. _pushService.SendToUserAsync() → FCM
5. تسجيل Run في NotificationCampaignRuns
Method رئيسي:

csharp
Task<int?> ExecuteAsync(int campaignId, string? triggerEventJson = null, CancellationToken ct = default);
7.2.2 TargetResolverService (مُحدّث v2.1)
المسار: RubikCare.Infrastructure/Services/Notifications/TargetResolverService.cs

الواجهة: ITargetResolverService

المسؤولية: تحديد الجمهور بناءً على TargetType و FilterType.

التعديلات v2.1:

✅ إضافة branches لكل TargetType:

ALL → كل المستخدمين النشطين

PATIENT → كل المرضى النشطين (مع فلترة ProgramId لو موجود)

PHARMACY → مستخدمي الصيدليات النشطة

CLINIC → مستخدمي العيادات النشطة

DOCTOR → (مؤقتاً فاضي — يحتاج جدول Doctors)

PHARMA_COMPANY → مستخدمي شركات الأدوية

RUBIKCARE_ADMIN → Platform Admins

✅ الفلاتر (INDIVIDUAL, BY_AREAS, BY_CLINICS, BY_SPECIALTIES) بتتطبق بعد تحديد الجمهور الأساسي

Flow:

text
1. حدد الجمهور الأساسي حسب TargetType
2. طبق الفلاتر (FilterType) على الجمهور
3. ارجع القائمة (Distinct)
7.2.3 TemplateRendererService
المسار: RubikCare.Infrastructure/Services/Notifications/TemplateRendererService.cs

الواجهة: ITemplateRendererService

المسؤولية: استبدال الـ Placeholders في الـ Template بالقيم الفعلية.

مثال:

text
Template: "مرحباً {PatientName}، تم تسجيلك في {ProgramName}"
User: { PatientName: "أحمد محمد", ProgramName: "دعم السكر" }
Result: "مرحباً أحمد محمد، تم تسجيلك في دعم السكر"
7.3 الطبقة 3: Execution Layer
7.3.1 ScheduleCalculator (جديد v2.1)
المسار: RubikCare.Infrastructure/Services/Notifications/ScheduleCalculator.cs

الواجهة: IScheduleCalculator

المسؤولية: حساب NextRunAt بناءً على RecurrenceType و ScheduleTime (بديل Cronos).

Methods:

csharp
DateTime? CalculateNextRun(NotificationCampaign campaign, DateTime? fromUtc = null);
DateTime? CalculateNextRun(
    CampaignRecurrenceType recurrenceType,
    TimeSpan? scheduleTime,
    string? recurrenceDaysOfWeek,
    int? recurrenceDayOfMonth,
    DateTime? startDate,
    DateTime? endDate,
    DateTime? fromUtc = null);
المنطق:

Once: يرجع StartDate (لو في المستقبل)

Daily: بكرة أو النهاردة على ScheduleTime

Weekly: أقرب يوم في RecurrenceDaysOfWeek (Cronos format: 0=Sunday, 6=Saturday)

Monthly: RecurrenceDayOfMonth في الشهر الحالي أو الجاي (null = آخر يوم)

⚠️ TimeZone: UTC (الـ UI بيبعت UTC).

7.3.2 CampaignSchedulerJob (مُحدّث v2.1)
المسار: RubikCare.Infrastructure/Jobs/Notification/CampaignSchedulerJob.cs

المسؤولية:

تشغيل دوري (Hangfire — كل دقيقة) للبحث عن الحملات المجدولة

تنفيذ الحملات التي حان وقتها (NextRunAt <= DateTime.UtcNow)

تحديث NextRunAt باستخدام ScheduleCalculator

لو NextRunAt = null → Status = Completed

التعديلات v2.1:

❌ شيلنا Cronos.CronExpression.Parse

✅ استخدمنا IScheduleCalculator

✅ Take(50) — بحد أقصى 50 حملة في الدورة

Hangfire Registration (في Program.cs):

csharp
RecurringJob.AddOrUpdate<CampaignSchedulerJob>(
    "campaign-scheduler",
    job => job.RunScheduledCampaignsAsync(CancellationToken.None),
    Cron.Minutely); // كل دقيقة
8. الـ UI Components
8.1 NotificationHub.razor (الصفحة الرئيسية)
المسار: Rubikcare.Web/Components/Pages/Admin/Notifications/NotificationHub.razor

التبويبات (بالترتيب):

📝 Templates - القوالب

📢 Campaigns - الحملات

⚡ Triggers - الإشعارات التلقائية

📊 Runs Log - سجل التنفيذ والإحصائيات

8.2 CampaignWizardComponent.razor (مُحدّث v2.1)
المسار: Rubikcare.Web/Components/Pages/Admin/Notifications/Components/CampaignWizardComponent.razor

الخطوات:

Step 1 - Template: اختيار القالب

Step 2 - Target: اختيار الجمهور (Patients/Pharmacies/Clinics/Doctors)

Step 3 - Schedule: Once أو Recurring

Step 4 - Review: مراجعة وحفظ

التعديلات v2.1:

❌ شيلنا _scheduleType (int) و _recurrenceType (int)

✅ استخدمنا _recurrenceType (نوع CampaignRecurrenceType)

❌ شيلنا GenerateCronExpression()

✅ أضفنا تحويل _executionTime → ScheduleTime (TimeSpan, UTC)

✅ أضفنا تحويل _selectedDaysOfWeek (1=Sunday..7=Saturday) → RecurrenceDaysOfWeek (0=Sunday..6=Saturday)

⚠️ مشكلة معروفة: ScheduleTime ممكن يطلع null لو _executionTime جاي بصيغة "HH:mm:ss" (بدل "HH:mm") — محتاج إصلاح في v2.2

8.3 TriggerWizardComponent.razor
الخطوات:

Step 1 - Event: اختيار البرنامج + نوع الحدث + القالب

Step 2 - Target: اختيار الجمهور + الفلاتر

Step 3 - Review: مراجعة وحفظ

أنواع الأحداث مع الأيقونات:

TriggerType	الاسم	الأيقونة	اللون
PatientInvited	دعوة مريض	fa-user-plus	#3B82F6
Enrolled	اشتراك في البرنامج	fa-user-check	#10B981
MedicationDeleted	حذف دواء	fa-trash-alt	#EF4444
MedicationNotTaken	عدم تناول دواء	fa-exclamation-triangle	#F59E0B
RepeatDispensation	صرف متكرر	fa-redo	#8B5CF6
DispensationMissed	عدم صرف الدواء	fa-clock	#6B7280
DoctorVisit	زيارة الطبيب	fa-stethoscope	#06B6D4
VisitMissed	عدم الزيارة	fa-calendar-times	#EC4899
8.4 TemplatesTab / TriggersTab / RunsTab
كل تبويب مسؤول عن عرض وإدارة نوع معين من البيانات.

8.5 NotificationHubClientService
المسار: Rubikcare.Web/Data/Services/NotificationHubClientService.cs

المسؤوليات:

إضافة Authorization Header تلقائياً

إضافة X-Organization-Id Header

التعامل مع الـ JSON responses

Error handling و logging

⚠️ نقطة مهمة: جميع الدوال تستخدم GetAsync<T>() و PostAsync<TRequest, TResponse>() لضمان إضافة الـ Headers. الدوال التي تستخدم _http.GetFromJsonAsync() مباشرة لن تعمل لأنها لا تضيف الـ Authorization.

⚠️ مشكلة معروفة (v2.1):

csharp
// ❌ مشكلة: بيبعت POST /api/notification-audience/preview (بدون campaignId)
public async Task<PreviewAudienceDto> PreviewAudienceAsync(PreviewAudienceRequest request)
{
    var result = await PostAsync<PreviewAudienceRequest, PreviewAudienceDto>("api/notification-audience/preview", request);
    return result ?? new PreviewAudienceDto();
}

// ✅ الصح: GET /api/notification-audience/preview/{campaignId}
public async Task<int> PreviewAudienceCountAsync(int campaignId)
{
    var result = await GetAsync<JsonElement>($"api/notification-audience/preview/{campaignId}");
    // ... extract count
}
9. Use Cases
UC-01: إنشاء قالب إشعار
Actor: Platform Admin / Pharma Company Admin
Precondition: مسجل دخول، عنده صلاحية إنشاء Templates
Flow:

المستخدم يفتح Notification Hub → Templates Tab

يضغط "New Template"

يملأ الحقول: Code, Name, Category, TitleAr/En, BodyAr/En, Placeholders

يضغط "Save"

النظام يستدعي POST /api/notification-templates

القالب يُحفظ في NotificationTemplates

Postcondition: القالب متاح للاستخدام في Campaigns و Triggers

UC-02: إنشاء حملة يدوية
Actor: Pharma Company Admin
Precondition: عنده قالب واحد على الأقل
Flow:

Notification Hub → Campaigns Tab → "New Campaign"

Step 1: اختيار Template

Step 2: اختيار TargetType (PATIENT/PHARMACY/...) + FilterType

Step 3: اختيار Schedule:

Once → StartDate

Daily → ScheduleTime

Weekly → ScheduleTime + RecurrenceDaysOfWeek

Monthly → ScheduleTime + RecurrenceDayOfMonth

Step 4: Review → Save

النظام يستدعي POST /api/notification-campaigns

الحملة تُحفظ كـ Draft (Status = 1)

Postcondition: الحملة في حالة Draft، محتاجة Activate

UC-03: تفعيل حملة
Actor: Pharma Company Admin
Precondition: الحملة في حالة Draft
Flow:

المستخدم يضغط زر Activate (▶)

النظام يستدعي POST /api/notification-campaigns/{id}/activate

Status = Active (2)

NextRunAt = ScheduleCalculator.CalculateNextRun(campaign)

Postcondition: الحملة جاهزة للتنفيذ، NextRunAt محسوب

UC-04: تنفيذ حملة فوري (Run Now)
Actor: Pharma Company Admin
Precondition: الحملة في حالة Active
Flow:

المستخدم يضغط زر Run Now (⚡)

النظام يستدعي POST /api/notification-campaigns/{id}/run-now

CampaignExecutionService.ExecuteAsync() يشتغل

TargetResolverService.ResolveAudienceAsync() → قائمة المستخدمين

لكل مستخدم: TemplateRendererService.Render() + INotificationService.SendToUserAsync() + INotificationService (In-App)

Run جديد يُسجل في NotificationCampaignRuns

Postcondition: الإشعارات اتبعتت، Run مسجل

UC-05: إنشاء Trigger
Actor: Pharma Company Admin
Precondition: عنده Program + Template
Flow:

Notification Hub → Triggers Tab → "New Trigger"

Step 1: اختيار Program + TriggerType + Template

Step 2: اختيار TargetType + FilterType

Step 3: Review → Save

النظام يستدعي POST /api/notification-triggers

الـ Trigger يتفعل تلقائياً

Postcondition: من الآن، أي حدث من النوع المحدد سيرسل الإشعار تلقائياً

UC-06: تفعيل/إيقاف Trigger
Actor: Pharma Company Admin
Flow:

المستخدم يضغط زر Toggle

النظام يستدعي POST /api/notification-triggers/{id}/toggle

IsActive يتبدل

Postcondition: الـ Trigger متوقف/مفعل

UC-07: معاينة الجمهور (Audience Preview) ⚠️
Actor: Pharma Company Admin
Precondition: الحملة موجودة
Flow:

المستخدم يضغط "Preview Audience"

النظام يستدعي GET /api/notification-audience/preview/{campaignId}

TargetResolverService.CountAudienceAsync() يشتغل

النظام يرجع عدد الجمهور

⚠️ مشكلة معروفة (v2.1): الـ NotificationHubClientService بيبعت POST /api/notification-audience/preview (بدون campaignId) → 404.

Postcondition: المستخدم يعرف كام شخص هيستلم قبل ما ينفذ (لما يتصلح)

UC-08: استقبال إشعار In-App
Actor: Patient / Pharmacy / Clinic
Flow:

المستخدم يفتح التطبيق

النظام يستدعي GET /api/notifications (عبر NotificationsController)

IMyNotificationService.GetRecentAsync() يرجع آخر 10 إشعارات

المستخدم يشوف الإشعارات في قائمة

Postcondition: الإشعارات ظاهرة، IsRead لسه false

UC-09: استقبال Push (FCM)
Actor: Patient (Mobile)
Flow:

المريض يسجل DeviceToken عبر POST /api/notifications/register-device

Token يُحفظ في DeviceTokens

عند إرسال حملة → FirebaseNotificationService.SendToUserAsync() → FCM

الإشعار يوصل للموبايل

Postcondition: الإشعار ظاهر في شريط الإشعارات

UC-10: استقبال Web Push
Actor: Patient (PWA)
Flow:

المستخدم يوافق على Web Push في المتصفح

Subscription يُحفظ

عند إرسال حملة → WebPushSenderService.SendToUserAsync()

الإشعار يوصل للمتصفح

Postcondition: الإشعار ظاهر في المتصفح

UC-11: حذف حملة (مُحدّث v2.1)
Actor: Pharma Company Admin
Precondition: الحملة موجودة
Flow:

المستخدم يضغط Delete

النظام يستدعي DELETE /api/notification-campaigns/{id}

الـ Controller بيحذف:
a. Notifications المرتبطة بالـ Runs
b. NotificationCampaignRuns
c. CampaignTargetFilters
d. NotificationCampaigns

SaveChangesAsync()

Postcondition: الحملة وكل بياناتها اتحذفت (بدون FK constraint errors)

10. Error Handling Patterns
10.1 Blazor → API
csharp
private async Task LoadDataAsync()
{
    _isLoading = true;
    StateHasChanged();
    
    try
    {
        var response = await HubService.GetCampaignsAsync();
        _campaigns = response ?? new List<CampaignListDto>();
    }
    catch (Exception ex)
    {
        System.Diagnostics.Debug.WriteLine($"❌ LoadDataAsync error: {ex.Message}");
        _campaigns = new List<CampaignListDto>();
    }
    finally
    {
        _isLoading = false;
        StateHasChanged();
    }
}
10.2 API → Service
csharp
public async Task<IActionResult> RunNow(int id, CancellationToken ct = default)
{
    try
    {
        var runId = await _executionService.ExecuteAsync(id, ct: ct);
        if (runId == null)
            return BadRequest(new { message = "Campaign not found or not active" });
        
        return Ok(new { runId });
    }
    catch (Exception ex)
    {
        _logger.LogError(ex, "RunNow failed for campaign {Id}", id);
        return StatusCode(500, new { message = "Internal error" });
    }
}
10.3 Service → DB
csharp
public async Task<int?> ExecuteAsync(int campaignId, string? triggerEventJson = null, CancellationToken ct = default)
{
    NotificationCampaign? campaign;
    await using (var db = await _dbFactory.CreateDbContextAsync(ct))
    {
        campaign = await db.NotificationCampaigns
            .Include(c => c.Template)
            .FirstOrDefaultAsync(c => c.Id == campaignId, ct);
    }
    
    if (campaign == null)
    {
        _logger.LogWarning("⚠️ Campaign {ID} not found", campaignId);
        return null;
    }
    
    if (campaign.Status != CampaignStatus.Active)
    {
        _logger.LogWarning("⚠️ Campaign {ID} not ACTIVE (Status={Status})", campaignId, campaign.Status);
        return null;
    }
    
    // ... تنفيذ
}
10.4 FCM/WebPush Failures
المتوقع:

فشل إرسال لـ user واحد → يُسجل في NotificationCampaignRun.ErrorsJson

الحملة تكمل لباقي المستخدمين

FailedCount يزيد

Status = PARTIAL لو فيه فشل جزئي

10.5 حالات الخطأ الشائعة
الحالة	السبب	الحل
Invalid column name 'NotificationTemplateTemplateID'	EF Core يولّد عمود وهمي	راجع BusinessDbContext.cs — .WithMany(t => t.Campaigns)
401 Unauthorized	Authorization Header مش موجود	استخدم GetAsync<T>() مش _http.GetFromJsonAsync()
JsonElement error	Controller يرجع رقم مباشر	تحقق من JsonValueKind.Number vs JsonValueKind.Object
زر Activate/RunNow لا يعمل	Endpoints مش موجودة	أضف [HttpPost("{id}/activate")]
Analytics لا تعرض بيانات	_stats مش بيتحمل	أضف await LoadStatsAsync() في LoadAllDataAsync
PendingModelChangesWarning	تغييرات في Model بدون Migration	Add-Migration + Update-Database
Campaign يُنشأ كـ Draft دائماً	CreateCampaignDto مفيش فيه Status	سلوك صحيح — Flow: Create → Draft → Activate
Blazor WebSocket disconnect	Timeout	withServerTimeout(60000) + withKeepAliveInterval(15000)
شاشة بيضاء في MAUI	استثناء صامت في Blazor	try/catch/finally + StateHasChanged()
DbUpdateException عند حذف Campaign 🆕	FK constraint FK_Notifications_NotificationCampaignRuns_CampaignRunID	احذف Notifications الأول (v2.1 fix)
ScheduleTime = NULL 🆕	_executionTime مش بصيغة "HH:mm"	استخدم parts.Length >= 2 + int.TryParse (v2.2 fix)
PreviewAudience 404 🆕	Client ↔ Controller mismatch	استخدم GET /api/notification-audience/preview/{id} (v2.2 fix)
11. Testing Checklist
11.1 ✅ Tested (مؤكد)
☑ NotificationTemplates CRUD (عبر API)
☑ NotificationCampaigns CRUD
☑ NotificationTriggers CRUD
☑ Activate/Pause Campaign (Status = Active = 2)
☑ Run Now Campaign
☑ NotificationTemplateTemplateID اتحذف (تم التحقق من الـ Snapshot)
☑ CronExpression اتحذف (Migration 20261204131928_ReplaceCronWithRecurrenceFields)
☑ RecurrenceType, ScheduleTime, RecurrenceDaysOfWeek, RecurrenceDayOfMonth اتضافوا (Migration)
☑ TargetResolverService بيشتغل مع PATIENT + ProgramId
☑ ScheduleCalculator بيحسب NextRunAt (Once/Daily/Weekly/Monthly)
☑ CampaignSchedulerJob بيستخدم ScheduleCalculator
☑ Delete endpoint بيحذف Notifications + Runs + Filters قبل الـ Campaign
11.2 ⏳ Not Tested (محتاج اختبار)
□ ScheduleTime بيتحفظ صح — من الـ UI للـ DB (مشكلة معروفة: ممكن يطلع null)
□ PreviewAudience — Endpoint جديد، لسه 404
□ In-App Notifications (IMyNotificationService) — هل بيشتغل فعلاً؟
□ FCM Push (FirebaseNotificationService) — هل بيوصل فعلاً للموبايل؟
□ Web Push (WebPushSenderService) — هل بيوصل للمتصفح؟
□ CampaignSchedulerJob — هل بيشتغل في الخلفية (Hangfire)?
□ TemplateRendererService — استبدال Placeholders
□ TargetResolverService — الفلاتر (Areas/Specialties/Clinics/Users)
□ Tenant Isolation — هل كل org بيشوف بياناته بس؟
□ NotificationsController — إدارة DeviceTokens
□ Trigger Execution — هل الـ Trigger بيشتغل فعلاً لما الحدث يحصل؟
11.3 ❌ Failed / Broken (مشاكل معروفة)
□ Build فاشل — ClinicControllerTests.cs (error CS0246: 'ClinicController' not found) — إصلاح منفصل
□ ScheduleTime = NULL في Campaign 13 — محتاج إصلاح CampaignWizardComponent.razor
□ PreviewAudience 404 — محتاج توحيد Client ↔ Controller
□ Warnings كتير في Mobile (MVVMTK0034) — مش مؤثرة بس بتزعج
□ _psppresentation.css / _pspmassege.css 404 — مشاكل CSS مش موجودة (مش في نطاق Notification Center)
□ Blazor WebSocket disconnect — محتاج AddHubOptions (مش في نطاق Notification Center)
11.4 Checklist اختبار يدوي (للمستقبل)
□ إنشاء Template جديد → يظهر في القائمة
□ إنشاء Campaign → يكون Draft (Status = 1)
□ Activate Campaign → Status = Active (2)، NextRunAt محسوب
□ Run Now → Run جديد في Runs Tab، TargetCount > 0
□ إنشاء Trigger → IsActive = true
□ Toggle Trigger → IsActive يتبدل
□ Preview Audience → عدد صحيح (بعد إصلاح الـ 404)
□ استقبال In-App Notification (بعد حملة)
□ استقبال FCM Push (موبايل)
□ استقبال Web Push (متصفح)
□ Delete Campaign → يحذف كل حاجة (بعد إصلاح v2.1)
12. Lessons Learned
12.1 أنماط فاشلة يجب تجنبها ❌
csharp
// ❌ خطأ - سي失败 بصمت في MAUI
@inject IApiService ApiService

// ✅ صحيح
[Parameter] public IApiService? ApiService { get; set; }
csharp
// ❌ خطأ - Authorization Header مش هيتبعت
return await _http.GetFromJsonAsync<List<TriggerListDto>>("api/notification-triggers");

// ✅ صحيح
return await GetAsync<List<TriggerListDto>>("api/notification-triggers");
csharp
// ❌ خطأ - CronExpression صيغة Quartz (6 حقول) مش Unix (5 حقول)
var cron = $"0 {minute} {hour} * * ?";  // ❌ Quartz
var cron = $"{minute} {hour} * * *";    // ✅ Unix

// ✅ صحيح - Cronos بيدعم 5 حقول Unix فقط
var cron = Cronos.CronExpression.Parse("0 9 * * *");  // ✅
csharp
// ❌ خطأ - قيم CampaignStatus القديمة (0-3)
public enum CampaignStatus { Draft = 0, Active = 1, Paused = 2, Completed = 3 }

// ✅ صحيح - القيم الفعلية (1-4)
public enum CampaignStatus { Draft = 1, Active = 2, Paused = 3, Completed = 4 }
12.2 أنماط صحيحة ✅
csharp
// ✅ Null-safety في Blazor
_data = response ?? new List<T>();

// ✅ StateHasChanged في finally
finally
{
    _isLoading = false;
    StateHasChanged();
}

// ✅ JsonElement parsing
if (result.ValueKind == JsonValueKind.Number)
    return result.GetInt32();
if (result.ValueKind == JsonValueKind.Object && result.TryGetProperty("campaignID", out var id))
    return id.GetInt32();

// ✅ ScheduleCalculator بدل Cronos
campaign.NextRunAt = _scheduleCalculator.CalculateNextRun(campaign);

// ✅ حذف Notifications قبل Campaign (عشان FK constraint)
var relatedNotifications = await db.Notifications
    .Where(n => n.CampaignRunID.HasValue && runIds.Contains(n.CampaignRunID.Value))
    .ToListAsync(ct);
db.Notifications.RemoveRange(relatedNotifications);
12.3 قرارات تقنية (ADR مختصرة)
القرار	السبب	البديل المرفوض
[NotMapped] TriggerType في NotificationCampaign	TriggerType بيخص NotificationTrigger مش Campaign	إضافته كـ column → تكرار
CampaignTargetFilter.NotificationTriggerId nullable	نفس الجدول يخدم Campaigns و Triggers	جدولين منفصلين → تعقيد
IMyNotificationService (In-App) منفصل عن INotificationService (Push)	فصل المسؤوليات	Interface واحد → لبس
NotificationAudienceController منفصل	Preview query مختلف عن CRUD	إضافته لـ CampaignsController → انتفاخ
CampaignStatus.Draft افتراضي	أمان — ما ينفعش تنفيذ حملة غلط	Active افتراضي → خطر
إزالة CronExpression واستبداله بـ CampaignRecurrenceType 🆕	المستخدم مش فاهم Cron	الإبقاء على Cron → تعقيد
ScheduleCalculator منفصل 🆕	فصل المسؤوليات — Service مستقل	وضع المنطق في CampaignSchedulerJob → انتفاخ
CampaignStatus يبدأ من 1 🆕	(الصح — الوثيقة القديمة كانت غلط)	البدء من 0 → لبس مع NULL
13. Troubleshooting Playbook
13.1 الأخطاء المعروفة
❌ المشكلة 1: Invalid column name 'NotificationTemplateTemplateID'
السبب: EF Core يولّد عمود وهمي بسبب عدم ربط الـ Inverse Navigation.
الحل: .WithMany(t => t.Campaigns) في BusinessDbContext.cs.
✅ الحالة: اتحلت في FixNotificationCampaignConfiguration (12/2/2026).

❌ المشكلة 2: 401 Unauthorized عند جلب الـ Triggers
السبب: GetTriggersAsync لا يرسل Authorization Header.
الحل: استخدم GetAsync<T>() مش _http.GetFromJsonAsync().

❌ المشكلة 3: JsonElement error عند حفظ Campaign
السبب: الـ Controller يرجع رقم مباشر (Ok(campaign.Id)) وليس object.
الحل: تحقق من JsonValueKind.Number vs JsonValueKind.Object.

❌ المشكلة 4: زر التشغيل (▶) لا يعمل
السبب: Endpoints /activate و /run-now غير موجودة.
الحل: إضافة [HttpPost("{id}/activate")] و [HttpPost("{id}/run-now")].

❌ المشكلة 5: Analytics لا تعرض بيانات
السبب: _stats لا يتم تحميله.
الحل: await LoadStatsAsync() في LoadAllDataAsync.

❌ المشكلة 6: PendingModelChangesWarning
السبب: تغييرات في Model بدون Migration.
الحل: Add-Migration + Update-Database.

❌ المشكلة 7: Campaign يُنشأ كـ Draft دائماً
السبب: CreateCampaignDto لا يحتوي على Status.
الحل: سلوك صحيح — Flow: Create → Draft → Activate.

❌ المشكلة 8: Blazor WebSocket disconnect
السبب: Timeout أو مشكلة في الاتصال.
الحل: withServerTimeout(60000) + withKeepAliveInterval(15000).

🆕 المشكلة 9: DbUpdateException عند حذف Campaign
الخطأ:

text
The DELETE statement conflicted with the REFERENCE constraint 
"FK_Notifications_NotificationCampaignRuns_CampaignRunID".
السبب: Notifications مرتبطة بـ NotificationCampaignRuns بدون CASCADE DELETE.
الحل (v2.1): في Delete endpoint، احذف Notifications و Runs و Filters قبل الـ Campaign.

csharp
// ✅ الحل
var runIds = campaign.Runs.Select(r => r.RunID).ToList();
if (runIds.Any())
{
    var relatedNotifications = await db.Notifications
        .Where(n => n.CampaignRunID.HasValue && runIds.Contains(n.CampaignRunID.Value))
        .ToListAsync(ct);
    if (relatedNotifications.Any())
        db.Notifications.RemoveRange(relatedNotifications);
}
if (campaign.Runs.Any())
    db.NotificationCampaignRuns.RemoveRange(campaign.Runs);
var filters = await db.CampaignTargetFilters
    .Where(f => f.CampaignId == id).ToListAsync(ct);
if (filters.Any())
    db.CampaignTargetFilters.RemoveRange(filters);
db.NotificationCampaigns.Remove(campaign);
await db.SaveChangesAsync(ct);
🆕 المشكلة 10: ScheduleTime = NULL بعد إنشاء Campaign
السبب: _executionTime ممكن يكون بصيغة "HH:mm:ss" (بدل "HH:mm")، فالـ if (parts.Length == 2) بيفشل.
الحل (v2.2): استخدم parts.Length >= 2 + int.TryParse في CampaignWizardComponent.razor.

csharp
// ✅ الحل
if (parts.Length >= 2 
    && int.TryParse(parts[0], out var localHour) 
    && int.TryParse(parts[1], out var localMinute))
{
    var utcTime = new TimeSpan(localHour, localMinute, 0) - TimeSpan.FromHours(2);
    if (utcTime < TimeSpan.Zero) utcTime = utcTime.Add(TimeSpan.FromHours(24));
    scheduleTime = utcTime;
}
🆕 المشكلة 11: PreviewAudience 404
الخطأ: POST /api/notification-audience/preview → 404
السبب: Client بيبعت POST بدون campaignId، لكن Controller معرّف GET /preview/{campaignId}.
الحل (v2.2): في NotificationHubClientService، استخدم GET /api/notification-audience/preview/{id} بدل POST /preview.

csharp
// ✅ الحل
public async Task<int> PreviewAudienceCountAsync(int campaignId)
{
    var result = await GetAsync<JsonElement>($"api/notification-audience/preview/{campaignId}");
    if (result.TryGetProperty("count", out var count))
        return count.GetInt32();
    return 0;
}
🆕 المشكلة 12: CampaignStatus القديم (0-3) vs الحقيقي (1-4)
الخطأ: الوثيقة القديمة كانت بتقول Draft=0, Active=1, Paused=2, Completed=3.
الصح: Draft=1, Active=2, Paused=3, Completed=4.
التأثير: أي كود بيعتمد على القيم القديمة هيفشل.
الحل: استخدم الأسماء (CampaignStatus.Active) مش الأرقام.

13.2 أوامر التشخيص (PowerShell + SQL)
PowerShell — فحص الملفات
powershell
cd C:\Users\shady\source\repos\Rubikans-Egy\Rubikcare.Full.Migration\

# Build
dotnet build --no-restore 2>&1 | Select-String -Pattern "error|Build succeeded|Build failed" | Select-Object -First 20

# فحص Entity
Get-Content "RubikCare.Domain\Entities\Notifications\NotificationCampaign.cs"

# فحص Controller
Get-Content "Api.Web\Controllers\Notifications\NotificationCampaignsController.cs"

# فحص Service
Get-Content "RubikCare.Infrastructure\Services\Notifications\CampaignExecutionService.cs"

# البحث عن نص في جميع الملفات
Get-ChildItem -Recurse -Filter "*.cs" | Select-String -Pattern "CronExpression" | Select-Object Path, LineNumber, Line

# قائمة الـ Migrations
Get-ChildItem -Path "RubikCare.Infrastructure\Migrations" -Filter "*.cs" | Where-Object { $_.Name -notlike "*.Designer.cs" } | Select-Object Name, LastWriteTime
SQL — فحص قاعدة البيانات
sql
-- 1. فحص عدد السجلات في كل جدول
SELECT 
    'Templates' AS TableName, COUNT(*) AS Count FROM NotificationTemplates
UNION ALL
SELECT 'Campaigns', COUNT(*) FROM NotificationCampaigns
UNION ALL
SELECT 'CampaignRuns', COUNT(*) FROM NotificationCampaignRuns
UNION ALL
SELECT 'Triggers', COUNT(*) FROM NotificationTriggers
UNION ALL
SELECT 'TriggerLogs', COUNT(*) FROM NotificationTriggerLogs
UNION ALL
SELECT 'TargetFilters', COUNT(*) FROM CampaignTargetFilters
UNION ALL
SELECT 'InAppNotifications', COUNT(*) FROM Notifications;

-- 2. فحص الحملات النشطة (Status = 2 = Active)
SELECT Id, Name, Status, CampaignType, RecurrenceType, ScheduleTime, NextRunAt, CreatedDate
FROM NotificationCampaigns
WHERE Status = 2  -- Active
ORDER BY CreatedDate DESC;

-- 3. فحص الـ Triggers النشطة
SELECT t.Id, t.ProgramId, t.TriggerType, t.TemplateId, t.IsActive, t.CreatedDate
FROM NotificationTriggers t
WHERE t.IsActive = 1
ORDER BY t.CreatedDate DESC;

-- 4. فحص آخر 10 Runs
SELECT TOP 10 r.RunID, r.CampaignID, c.Name AS CampaignName, 
       r.RunAt, r.TargetCount, r.SentCount, r.FailedCount, r.Status, r.DurationMs
FROM NotificationCampaignRuns r
LEFT JOIN NotificationCampaigns c ON r.CampaignID = c.Id
ORDER BY r.RunAt DESC;

-- 5. فحص الإحصائيات (Last 30 days)
SELECT 
    COUNT(*) AS TotalRuns,
    SUM(TargetCount) AS TotalTarget,
    SUM(SentCount) AS TotalSent,
    SUM(FailedCount) AS TotalFailed,
    CASE WHEN SUM(TargetCount) > 0 
         THEN (SUM(SentCount) * 100 / SUM(TargetCount)) 
         ELSE 0 END AS SuccessRate
FROM NotificationCampaignRuns
WHERE RunAt >= DATEADD(DAY, -30, GETDATE());

-- 6. فحص الـ Columns في NotificationCampaigns (بعد v2.1)
SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'NotificationCampaigns'
ORDER BY ORDINAL_POSITION;
فحص الـ API
powershell
# Templates
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-templates" -Method GET -Headers @{ "Authorization" = "Bearer YOUR_TOKEN" }

# Campaigns
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-campaigns" -Method GET

# Triggers
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-triggers" -Method GET

# Stats
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-campaign-runs/stats" -Method GET

# Audience Preview
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-audience/preview/1" -Method GET
14. Change Log + Next Steps
14.1 Change Log
الإصدار	التاريخ	التغييرات
1.0	2026-12-03 (الوثيقة القديمة)	الإصدار الأولي — 14 جزء
2.0	2026-12-03	تحديث شامل: 3 طبقات + NotificationAudienceController + NotificationsController + In-App Notifications + FCM + Web Push + Use Cases (10) + Error Handling Patterns + Testing Checklist + Lessons Learned + Troubleshooting Playbook محدّث
2.1	2026-12-05	تحديث جوهري:
❌ إزالة CronExpression واستبداله بـ CampaignRecurrenceType
✅ إضافة ScheduleCalculator
✅ إصلاح TargetResolverService (branches لكل TargetType)
✅ إصلاح Activate (ScheduleCalculator بدل UtcNow.AddMinutes(1))
✅ إصلاح Delete (حذف Notifications + Runs + Filters قبل Campaign)
⚠️ تصحيح CampaignStatus (Draft=1, Active=2, Paused=3, Completed=4)
⚠️ تصحيح CampaignTargetType (ALL=99، أسماء CAPS)
🆕 Migration 20261204131928_ReplaceCronWithRecurrenceFields
🆕 Use Case 11 (Delete Campaign)
🆕 Troubleshooting 9, 10, 11, 12
14.2 ما تم إنجازه ✅ (محدّث v2.1)
Database & Migrations
☑ إنشاء جداول NotificationTemplates, NotificationCampaigns, NotificationCampaignRuns
☑ إنشاء جداول NotificationTriggers, NotificationTriggerLogs
☑ إنشاء جدول CampaignTargetFilters
☑ إصلاح مشكلة NotificationTemplateTemplateID (اتحذف نهائياً)
☑ إزالة CronExpression واستبداله بـ RecurrenceType + ScheduleTime + RecurrenceDaysOfWeek + RecurrenceDayOfMonth
☑ Migration 20261204131928_ReplaceCronWithRecurrenceFields مطبقة
☑ TriggerType لسه [NotMapped] في NotificationCampaign (صح)
API Controllers (7 Controllers)
☑ NotificationTemplatesController (CRUD كامل)
☑ NotificationCampaignsController (CRUD + Activate/Pause/RunNow + Delete محسّن)
☑ NotificationTriggersController (CRUD + Toggle)
☑ NotificationCampaignRunsController (Stats + ByCampaign)
☑ NotificationLookupsController (Areas/Specialties/Clinics/Users)
☑ NotificationAudienceController (Preview Audience)
☑ NotificationsController (Individual Notifications: DeviceTokens + In-App)
Services (الطبقات الثلاث)
☑ FirebaseNotificationService (FCM Push)
☑ WebPushSenderService (Web Push)
☑ NotificationService (In-App, IMyNotificationService)
☑ CampaignExecutionService
☑ TargetResolverService (مُحدّث — branches لكل TargetType)
☑ TemplateRendererService
☑ ScheduleCalculator (جديد — بديل Cronos)
☑ CampaignSchedulerJob (مُحدّث — يستخدم ScheduleCalculator)
Blazor UI
☑ NotificationHub.razor مع 4 تبويبات
☑ CampaignWizardComponent (4 خطوات — بدون CronExpression)
☑ TriggerWizardComponent (3 خطوات)
☑ TemplatesTab, TriggersTab, RunsTab
☑ إزالة Trigger من Campaign Wizard Schedule
☑ إعادة ترتيب التبويبات (Templates → Campaigns → Triggers → Runs)
Fixes
☑ إصلاح Authorization Header في GetTriggersAsync
☑ إصلاح JsonElement parsing (Number vs Object)
☑ إصلاح GetStatsValue (PascalCase vs camelCase)
☑ إصلاح Analytics/Runs Log
☑ إصلاح Delete endpoint (FK constraint)
☑ إصلاح Activate (NextRunAt من ScheduleCalculator)
☑ إصلاح TargetResolverService (branches لكل TargetType)
14.3 ما لم يُنجز بعد 🔄 (محدّث v2.1)
Bugs معروفة (v2.2)
□ ScheduleTime = NULL — CampaignWizardComponent.razor (parts.Length >= 2)
□ PreviewAudience 404 — NotificationHubClientService (GET بدل POST)
□ ClinicControllerTests.cs — Build error (CS0246) — مش في النطاق
UI/UX Improvements
□ Empty States ذكية
□ Tooltips عند التبويبات
□ Quick Start Guide
□ ألوان مميزة لكل تبويب
□ Badges للعدد في كل تبويب
□ Animations
□ Responsive Design
Testing & Quality
□ Unit Tests للـ Services
□ Integration Tests للـ API
□ E2E Tests للـ UI
□ Load Testing للـ Campaign Execution
□ Security Audit
□ اختبار FCM Push فعلياً على موبايل
□ اختبار Web Push فعلياً على متصفح
□ اختبار In-App Notifications فعلياً
□ اختبار Trigger Execution (لما حدث يحصل)
□ اختبار ScheduleCalculator (كل الـ RecurrenceTypes)
Features متقدمة
□ Bulk Actions
□ Campaign Duplication
□ Export/Import Templates (JSON/CSV)
□ Template Preview
□ Campaign Analytics (رسوم بيانية)
□ A/B Testing
□ Segmentation Advanced
□ Personalization Engine
□ Delivery Reports
□ Unsubscribe Management
Triggers Enhancements
□ أيقونات ملونة للأحداث (تم تحضير الألوان لكن لم تُطبق)
□ Preview للـ Trigger قبل الحفظ
□ Test Trigger (إرسال تجريبي)
Documentation
□ API Documentation (Swagger/OpenAPI)
□ User Manual
□ Admin Guide
□ Deployment Guide
مشاكل معروفة (خارج النطاق)
□ Build فاشل — ClinicControllerTests.cs (error CS0246)
□ Warnings كتير في Mobile (MVVMTK0034) — مش مؤثرة
□ _psppresentation.css / _pspmassege.css 404 — مشاكل CSS مش موجودة
□ Blazor WebSocket disconnect — محتاج AddHubOptions
14.4 Roadmap (مقترح v2.2)
الأولوية	المهمة	التقدير
🔴 1	إصلاح ScheduleTime = NULL (parts.Length >= 2)	15 دقيقة
🔴 2	إصلاح PreviewAudience 404 (GET بدل POST)	15 دقيقة
🔴 3	إصلاح Build (ClinicControllerTests)	30 دقيقة
🟡 4	اختبار FCM + Web Push + In-App فعلياً	1-2 يوم
🟡 5	Testing Checklist كامل (11.4)	2-3 أيام
🟡 6	UI/UX Improvements	1-2 يوم
🟢 7	Trigger Wizard Enhancement	1 يوم
🟢 8	Campaign Features (Bulk/Duplicate/Export)	2-3 أيام
🟢 9	Production Deployment	1-2 يوم
📞 معلومات الاتصال والدعم
👨‍💻 المطور الرئيسي
الاسم: يوسف شادي

الدور: المطور والمتحدث الرسمي للفريق

المشروع: RubikCare — منصة إدارة برامج دعم المرضى (PSP)

البلد: مصر

🛠️ بيئة التطوير
.NET: 10

IDE: VS.NET 2026

UI Framework: Blazor Server + .NET MAUI

Architecture: Clean Architecture

Database: SQL Server (RubikCare_Dev_V2)

Background Jobs: Hangfire

📂 المسارات المهمة
text
المشروع: C:\Users\shady\source\repos\Rubikans-Egy\Rubikcare.Full.Migration\
الـ API: Api.Web
الـ UI: Rubikcare.Web
الـ Domain: RubikCare.Domain
الـ Application: RubikCare.Application
الـ Infrastructure: RubikCare.Infrastructure
🌐 الـ Ports
Blazor UI: localhost:5067

API: localhost:5235

SQL Server: 161.97.105.83\RUBIKCARE

📝 ملاحظات ختامية
💡 نصائح للمطور الجديد
افهم الطبقات الثلاث (Delivery / Orchestration / Execution) قبل أي كود

ما تخلطش بين INotificationService (Push) و IMyNotificationService (In-App)

استخدم CampaignStatus بالأسماء (مش الأرقام) — لأن الـ enum اتغير

استخدم ScheduleCalculator — مش Cronos (اتشال)

اختبر كل تغيير محلياً قبل النشر

وثّق كل قرار تقني في الـ Code Comments

⚠️ تحذيرات مهمة
لا تحذف Migrations مطبقة على Production

لا تعدل الـ Schema مباشرة في DB — استخدم Migrations

لا تضع Secrets في الـ Code — استخدم User Secrets أو Environment Variables

لا تنسى الـ Authorization في الـ Endpoints الجديدة

لا تهمل الـ Logging — مهم جداً للتشخيص

NotificationCampaign.TriggerType لسه [NotMapped] — ما تحاولش تحفظه في DB

CampaignStatus يبدأ من 1 — Draft = 1, Active = 2, Paused = 3, Completed = 4

CampaignTargetType أسماء CAPS — PATIENT, PHARMACY, ALL = 99

🎓 مصادر للتعلم
EF Core: https://learn.microsoft.com/ef/core

Blazor Server: https://learn.microsoft.com/aspnet/core/blazor

Clean Architecture: https://github.com/jasontaylordev/CleanArchitecture

ASP.NET Core: https://learn.microsoft.com/aspnet/core

Firebase Cloud Messaging: https://firebase.google.com/docs/cloud-messaging

Hangfire: https://www.hangfire.io/

🏁 الخلاصة
Notification Center هو نظام متكامل وناضج يدير 3 طبقات من الإشعارات:

Delivery (FCM + Web Push + In-App)

Orchestration (Templates + Campaigns + Triggers)

Execution (Target Resolution + Rendering + Delivery)

في v2.1:

✅ CronExpression اتشال واستبدل بـ CampaignRecurrenceType (Once/Daily/Weekly/Monthly) — أبسط للمستخدم

✅ ScheduleCalculator بيحسب NextRunAt (بديل Cronos)

✅ TargetResolverService بيشتغل مع كل TargetType (مش بس ALL)

✅ Delete endpoint بيحذف كل البيانات المرتبطة (بدون FK errors)

⚠️ CampaignStatus و CampaignTargetType اتصححوا (الوثيقة القديمة كانت غلط)

❌ ScheduleTime = NULL و PreviewAudience 404 — لسه محتاجين إصلاح في v2.2

الحالة الحالية: ✅ Production-Ready للاستخدام الأساسي (مع ملاحظات v2.2)

الخطوة الجاية: إصلاح المشاكل المتبقية (v2.2) + Testing شامل.

📅 تاريخ آخر تحديث: 2026-12-05
👤 آخر محدث: يوسف شادي
📌 الإصدار: v2.1.0
📚 المرجع: B2C Documentation Style

هذه الوثيقة حية ومستمرة — سيتم تحديثها مع كل تطور في المشروع.

نهاية الوثيقة ✅

text

---

## 📌 ملاحظات على الوثيقة v2.1

### ✅ ما تم توثيقه بدقة (من الكود الفعلي):
- Schema الجديد (بدون CronExpression)
- `CampaignStatus` و `CampaignTargetType` الصح
- `ScheduleCalculator` و `TargetResolverService` المُحدثين
- Migration `20261204131928_ReplaceCronWithRecurrenceFields`
- Use Cases (11 UC)
- Troubleshooting (12 مشكلة)

### ⚠️ ما يحتاج مراجعة منك:
1. **`ScheduleTime = NULL`** — إصلاح v2.2 (مذكور في Troubleshooting 10)
2. **`PreviewAudience` 404** — إصلاح v2.2 (مذكور في Troubleshooting 11)
3. **`DeviceTokens` حقول** — `<!-- TODO: Verify from code -->`
4. **`NotificationsController` endpoints** — `<!-- TODO: Verify from code -->`
5. **`FirebaseNotificationService` methods** — `<!-- TODO: Verify from code -->`

---
