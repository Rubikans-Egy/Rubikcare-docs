# 📘 Notification Center — التوثيق الشامل v2.0

**الإصدار:** 2.0  
**التاريخ:** 2026-12-03  
**الحالة:** ✅ موثق بالكامل — مع تحديد ما لم يُختبر  
**الجمهور:** فريق التطوير + AI Assistants  
**المرجع الإلزامي:** يُقرأ قبل أي تطوير في Notification Center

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

**⚠️ نقطة مهمة:** Notification Center مش طبقة واحدة — هو **3 طبقات متكاملة**:

```
┌─────────────────────────────────────────────────────────────┐
│  Layer 1: Notification Delivery (توصيل الإشعارات)          │
│  - INotificationService → FCM Push (Firebase)              │
│  - WebPushSenderService → Web Push (PWA)                   │
│  - IMyNotificationService → In-App (DB: Notifications)     │
│  - NotificationsController → إدارة DeviceTokens + جلب      │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  Layer 2: Notification Orchestration (تنسيق الحملات)       │
│  - NotificationTemplatesController → CRUD Templates        │
│  - NotificationCampaignsController → CRUD + Activate/Pause │
│  - NotificationTriggersController → CRUD + Toggle          │
│  - NotificationCampaignRunsController → Runs + Stats       │
│  - NotificationLookupsController → Areas/Specialties/...   │
│  - NotificationAudienceController → Preview Audience 🆕    │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  Layer 3: Notification Execution (تنفيذ الحملات)           │
│  - CampaignExecutionService → ينفذ الحملة                  │
│  - TargetResolverService → يحدد الجمهور                    │
│  - TemplateRendererService → يستبدل Placeholders           │
│  - CampaignSchedulerJob → Background Job (Cron)            │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 المستخدمون المستهدفون

| نوع المستخدم | OrganizationType | الصلاحيات |
|-------------|------------------|-----------|
| **Platform Admin** (RubikCare) | 1 | يرى كل الحملات والقوالب |
| **Pharma Company** | 2 | يرى حملاته وبرامجه فقط |
| **Pharmacy** | 3 | يرى حملات الصيدليات فقط |
| **Clinic** | 4 | يرى حملات العيادات فقط |

### 1.4 End-to-End Flow

```
1️⃣  إنشاء قالب (Template)
    └─ NotificationTemplatesController → NotificationTemplates table

2️⃣  إنشاء حملة (Campaign) أو Trigger
    └─ NotificationCampaignsController / NotificationTriggersController

3️⃣  تفعيل (Activate)
    └─ POST /api/notification-campaigns/{id}/activate → Status = Active

4️⃣  تنفيذ (Execution)
    ├─ Manual: Run Now → CampaignExecutionService.ExecuteAsync()
    └─ Scheduled: CampaignSchedulerJob → يفحص NextRunAt <= UtcNow

5️⃣  تحديد الجمهور (Target Resolution)
    └─ TargetResolverService.ResolveAsync() → يرجع قائمة UserProfiles

6️⃣  Rendering (Template Render)
    └─ TemplateRendererService.Render() → يستبدل {Placeholders}

7️⃣  التوصيل (Delivery)
    ├─ FCM Push → FirebaseNotificationService
    ├─ Web Push → WebPushSenderService
    └─ In-App → NotificationService (DB)

8️⃣  التسجيل (Logging)
    └─ NotificationCampaignRuns (Run record) + NotificationTriggerLogs
```

---

## 2. البنية المعمارية

### 2.1 Clean Architecture

```
┌─────────────────────────────────────────────────┐
│  Presentation Layer (Blazor Server)             │
│  Rubikcare.Web                                  │
└──────────────────┬──────────────────────────────┘
                   │ HTTP/JSON
┌──────────────────▼──────────────────────────────┐
│  API Layer (ASP.NET Core)                       │
│  Api.Web                                        │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│  Application Layer (DTOs, Interfaces)           │
│  RubikCare.Application                          │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│  Domain Layer (Entities, Enums)                 │
│  RubikCare.Domain                               │
└──────────────────┬──────────────────────────────┘
                   │
┌──────────────────▼──────────────────────────────┐
│  Infrastructure Layer (EF Core, Services)       │
│  RubikCare.Infrastructure                       │
└─────────────────────────────────────────────────┘
```

### 2.2 Folder Structure

```
Rubikcare.Full.Migration/
├── RubikCare.Domain/
│   └── Entities/Notifications/
│       ├── NotificationTemplate.cs
│       ├── NotificationCampaign.cs
│       ├── NotificationCampaignRun.cs
│       ├── NotificationTrigger.cs
│       ├── NotificationTriggerLog.cs
│       └── CampaignTargetFilter.cs
│
├── RubikCare.Application/
│   ├── DTOs/Notification/
│   │   ├── CreateTemplateDto.cs
│   │   ├── CreateCampaignDto.cs
│   │   ├── CreateTriggerDto.cs
│   │   ├── CampaignTargetFilterDto.cs
│   │   └── ...
│   └── Interfaces/
│       ├── INotificationService.cs
│       ├── IMyNotificationService.cs
│       └── Notification/
│           ├── ICampaignExecutionService.cs
│           ├── ITargetResolverService.cs
│           └── ITemplateRendererService.cs
│
├── RubikCare.Infrastructure/
│   ├── Data/BusinessDbContext.cs
│   ├── Services/
│   │   ├── FirebaseNotificationService.cs
│   │   ├── NotificationService.cs
│   │   └── Notifications/
│   │       ├── CampaignExecutionService.cs
│   │       ├── TargetResolverService.cs
│   │       └── TemplateRendererService.cs
│   ├── Jobs/Notification/
│   │   └── CampaignSchedulerJob.cs
│   └── Migrations/
│
├── Api.Web/
│   ├── Controllers/
│   │   ├── NotificationsController.cs          🆕
│   │   └── Notifications/
│   │       ├── NotificationAudienceController.cs  🆕
│   │       ├── NotificationCampaignRunsController.cs
│   │       ├── NotificationCampaignsController.cs
│   │       ├── NotificationLookupsController.cs
│   │       ├── NotificationTemplatesController.cs
│   │       └── NotificationTriggersController.cs
│   └── Services/
│       └── WebPushSenderService.cs             🆕
│
└── Rubikcare.Web/
    └── Components/Pages/Admin/Notifications/
        ├── NotificationHub.razor
        ├── Components/
        │   ├── CampaignWizardComponent.razor
        │   ├── TriggerWizardComponent.razor
        │   ├── TemplatesTab.razor
        │   ├── TriggersTab.razor
        │   └── RunsTab.razor
        └── Data/Services/
            └── NotificationHubClientService.cs
```

### 2.3 Communication Flow

```
Blazor UI → NotificationHubClientService → HttpClient → API Controller
                                                    ↓
                                              BusinessDbContext
                                                    ↓
                                              SQL Server (RubikCare_Dev_V2)
```

### 2.4 Authentication & Tenant Isolation

- **JWT Token** يُرسل في Header: `Authorization: Bearer {token}`
- **X-Organization-Id** Header لتحديد المنظمة الحالية
- **Tenant Isolation**: كل مستخدم يرى بيانات منظومته فقط (عبر `ICurrentTenantService`)
- **Platform Admin** يرى كل البيانات

---

## 3. قاعدة البيانات

### 3.1 معلومات الاتصال

```
Server: 161.97.105.83\RUBICKCARE
Database: RubikCare_Dev_V2
```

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
```

#### 3.2.2 NotificationCampaigns

```sql
CREATE TABLE NotificationCampaigns (
    Id                  INT IDENTITY(1,1) PRIMARY KEY,
    Name                NVARCHAR(200) NOT NULL,
    Description         NVARCHAR(1000),
    CampaignType        INT NOT NULL,           -- 1=Manual, 2=Triggered
    SourceType          INT NOT NULL,           -- 1=PSP
    ProgramId           INT NULL FK → PSPPrograms,
    TargetType          INT NOT NULL,           -- 1=Patient, 2=Pharmacy, etc.
    FilterType          INT NOT NULL,           -- 1=All, 2=ByArea, etc.
    TemplateId          INT NOT NULL FK → NotificationTemplates,
    Status              INT NOT NULL DEFAULT 0, -- 0=Draft, 1=Active, 2=Paused, 3=Completed
    OwnerOrganizationId INT NOT NULL,
    CreatedDate         DATETIME2 NOT NULL,
    LastModifiedDate    DATETIME2 NULL,
    StartDate           DATETIME2 NULL,
    EndDate             DATETIME2 NULL,
    NextRunAt           DATETIME2 NULL,
    CronExpression      NVARCHAR(100)
);

-- Indexes
CREATE INDEX IX_NotificationCampaigns_ProgramId ON NotificationCampaigns(ProgramId);
CREATE INDEX IX_NotificationCampaigns_Status ON NotificationCampaigns(Status);
CREATE INDEX IX_NotificationCampaigns_TemplateId ON NotificationCampaigns(TemplateId);
```

**⚠️ ملاحظات مهمة:**
- ❌ لا يوجد عمود `NotificationTemplateTemplateID` (تم حذفه نهائياً في `FixNotificationCampaignConfiguration`)
- ⚠️ `TriggerType` موجود في الـ Entity لكنه `[NotMapped]` — يعني **مش column في الجدول**

#### 3.2.3 NotificationCampaignRuns

```sql
CREATE TABLE NotificationCampaignRuns (
    RunID               INT IDENTITY(1,1) PRIMARY KEY,
    CampaignID          INT NOT NULL FK → NotificationCampaigns,
    RunAt               DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    TargetCount         INT NOT NULL DEFAULT 0,
    SentCount           INT NOT NULL DEFAULT 0,
    FailedCount         INT NOT NULL DEFAULT 0,
    Status              NVARCHAR(30) NOT NULL DEFAULT 'PENDING',
    ErrorsJson          NVARCHAR(MAX),
    DurationMs          INT NULL,
    TriggerEventJson    NVARCHAR(MAX)
);

-- Indexes
CREATE INDEX IX_NotificationCampaignRuns_CampaignID ON NotificationCampaignRuns(CampaignID);
CREATE INDEX IX_NotificationCampaignRuns_RunAt ON NotificationCampaignRuns(RunAt);
CREATE INDEX IX_NotificationCampaignRuns_Status ON NotificationCampaignRuns(Status);
```

#### 3.2.4 NotificationTriggers

```sql
CREATE TABLE NotificationTriggers (
    Id                  INT IDENTITY(1,1) PRIMARY KEY,
    ProgramId           INT NOT NULL FK → PSPPrograms,
    TriggerType         INT NOT NULL,           -- 1=PatientInvited, 2=Enrolled, etc.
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
```

**⚠️ ملاحظة:** `TargetUserType` **مش موجود** في `NotificationTriggers` (الوثيقة القديمة كانت غلط).

#### 3.2.5 NotificationTriggerLogs

```sql
CREATE TABLE NotificationTriggerLogs (
    Id                  INT IDENTITY(1,1) PRIMARY KEY,
    TriggerId           INT NOT NULL FK → NotificationTriggers,
    TargetUserId        INT NOT NULL,           -- ⚠️ NOT NULL (مش nullable)
    TargetUserType      NVARCHAR(50) NOT NULL,  -- ⚠️ string(50) NOT NULL (مش int?)
    Status              INT NOT NULL,           -- 0=Pending, 1=Sent, 2=Failed
    TriggeredDate       DATETIME2 NOT NULL,
    SentDate            DATETIME2 NULL,
    ErrorMessage        NVARCHAR(1000)
);

-- Indexes
CREATE INDEX IX_NotificationTriggerLogs_TargetUserId ON NotificationTriggerLogs(TargetUserId);
CREATE INDEX IX_NotificationTriggerLogs_TriggerId ON NotificationTriggerLogs(TriggerId);
```

**⚠️ تناقض مع الوثيقة القديمة:**
- `TargetUserId`: `INT NOT NULL` (مش `INT? NULL`)
- `TargetUserType`: `NVARCHAR(50) NOT NULL` (مش `INT? NULL`)

#### 3.2.6 CampaignTargetFilters

```sql
CREATE TABLE CampaignTargetFilters (
    Id                      INT IDENTITY(1,1) PRIMARY KEY,
    CampaignId              INT NULL FK → NotificationCampaigns,
    NotificationTriggerId   INT NULL FK → NotificationTriggers,
    FilterCategory          NVARCHAR(50) NOT NULL,  -- AreaId, SpecialtyId, ClinicId, UserId
    FilterValue             NVARCHAR(100) NOT NULL
);
```

**⚠️ ملاحظة:** `CampaignId` و `NotificationTriggerId` الاتنين nullable — يعني ممكن الفلتر يتبع Campaign أو Trigger. **مفيش CHECK constraint** يمنع إن الاتنين يكونوا null أو مليانين. (محتاج إضافة `<!-- TODO: Add CHECK constraint -->`).

#### 3.2.7 Notifications (In-App)

```sql
CREATE TABLE Notifications (
    NotificationID      INT IDENTITY(1,1) PRIMARY KEY,
    UserProfileID       INT NOT NULL,
    Title               NVARCHAR(200) NOT NULL,
    Message             NVARCHAR(1000) NOT NULL,
    Url                 NVARCHAR(500) NULL,
    IsRead              BIT NOT NULL DEFAULT 0,
    CreatedDate         DATETIME2 NOT NULL DEFAULT GETUTCDATE()
);
```

<!-- TODO: Verify from code — الحقول الفعلية لجدول Notifications -->

#### 3.2.8 DeviceTokens

```sql
CREATE TABLE DeviceTokens (
    DeviceTokenID       INT IDENTITY(1,1) PRIMARY KEY,
    UserProfileID       INT NOT NULL,
    Token               NVARCHAR(500) NOT NULL,
    Platform            NVARCHAR(50) NOT NULL,  -- Android, iOS, Web
    IsActive            BIT NOT NULL DEFAULT 1,
    CreatedDate         DATETIME2 NOT NULL DEFAULT GETUTCDATE(),
    LastUsedDate        DATETIME2 NULL
);
```

<!-- TODO: Verify from code — الحقول الفعلية لجدول DeviceTokens -->

### 3.3 العلاقات (Relationships)

```
NotificationTemplates 1───N NotificationCampaigns
NotificationTemplates 1───N NotificationTriggers
NotificationCampaigns 1───N NotificationCampaignRuns
NotificationCampaigns 1───N CampaignTargetFilters
NotificationTriggers  1───N NotificationTriggerLogs
NotificationTriggers  1───N CampaignTargetFilters
PSPPrograms         1───N NotificationCampaigns
PSPPrograms         1───N NotificationTriggers
UserProfiles        1───N Notifications
UserProfiles        1───N DeviceTokens
```

---

## 4. الـ Entities

### 4.1 NotificationTemplate.cs

```csharp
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
```

### 4.2 NotificationCampaign.cs

```csharp
public class NotificationCampaign
{
    [Key] public int Id { get; set; }
    [Required][MaxLength(200)] public string Name { get; set; } = string.Empty;
    [MaxLength(1000)] public string? Description { get; set; }
    [Required] public CampaignType CampaignType { get; set; }
    [Required] public CampaignSourceType SourceType { get; set; }
    public int? ProgramId { get; set; }
    public PSPProgram? Program { get; set; }  // ✅ بدون [ForeignKey]
    [Required] public CampaignTargetType TargetType { get; set; }
    [Required] public CampaignFilterType FilterType { get; set; }
    [Required] public int TemplateId { get; set; }
    public NotificationTemplate Template { get; set; } = null!;  // ✅ بدون [ForeignKey]
    [NotMapped] public TriggerType? TriggerType { get; set; }  // ⚠️ NotMapped
    [Required] public CampaignStatus Status { get; set; } = CampaignStatus.Draft;
    [Required] public int OwnerOrganizationId { get; set; }
    public DateTime CreatedDate { get; set; } = DateTime.UtcNow;
    public DateTime? LastModifiedDate { get; set; }
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public DateTime? NextRunAt { get; set; }
    [MaxLength(100)] public string? CronExpression { get; set; }
    
    // Navigation
    public ICollection<CampaignTargetFilter> TargetFilters { get; set; } = new List<CampaignTargetFilter>();
    public ICollection<NotificationCampaignRun> Runs { get; set; } = new List<NotificationCampaignRun>();
}
```

### 4.3 NotificationCampaignRun.cs

```csharp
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
    /// <summary>PENDING / RUNNING / SUCCESS / FAILED / PARTIAL</summary>
    [Required][MaxLength(30)] public string Status { get; set; } = "PENDING";
    public string? ErrorsJson { get; set; }
    public int? DurationMs { get; set; }
    /// <summary>بيانات الحدث لو Run من Trigger</summary>
    public string? TriggerEventJson { get; set; }
}
```

### 4.4 NotificationTrigger.cs

```csharp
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
    
    // Navigation
    public ICollection<CampaignTargetFilter> TargetFilters { get; set; } = new List<CampaignTargetFilter>();
    public ICollection<NotificationTriggerLog> Logs { get; set; } = new List<NotificationTriggerLog>();
}
```

### 4.5 NotificationTriggerLog.cs

```csharp
public class NotificationTriggerLog
{
    [Key] public int Id { get; set; }
    public int TriggerId { get; set; }
    [ForeignKey(nameof(TriggerId))] public virtual NotificationTrigger? Trigger { get; set; }
    public int TargetUserId { get; set; }           // ⚠️ NOT NULL
    [Required][MaxLength(50)] public string TargetUserType { get; set; } // ⚠️ string(50) NOT NULL
    public int Status { get; set; }                 // 0=Pending, 1=Sent, 2=Failed
    public DateTime TriggeredDate { get; set; }
    public DateTime? SentDate { get; set; }
    [MaxLength(1000)] public string? ErrorMessage { get; set; }
}
```

### 4.6 CampaignTargetFilter.cs

```csharp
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
```

### 4.7 Enums

```csharp
public enum CampaignType { Manual = 1, Triggered = 2 }
public enum CampaignSourceType { PSP = 1 }
public enum CampaignStatus { Draft = 0, Active = 1, Paused = 2, Completed = 3 }
public enum CampaignTargetType { 
    Patient = 1, Pharmacy = 2, Clinic = 3, Doctor = 4, 
    All = 5, PharmaCompany = 6, RubikCareAdmin = 7 
}
public enum CampaignFilterType { 
    All = 1, ByAreas = 2, BySpecialties = 3, ByClinics = 4, Individual = 5 
}
public enum TriggerType { 
    PatientInvited = 1, Enrolled = 2, MedicationDeleted = 3,
    MedicationNotTaken = 4, RepeatDispensation = 5,
    DispensationMissed = 6, DoctorVisit = 7, VisitMissed = 8
}
public enum TriggerLogStatus { Pending = 0, Sent = 1, Failed = 2 }
```

---

## 5. الـ DTOs

### 5.1 CreateCampaignDto.cs

```csharp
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
    public DateTime? StartDate { get; set; }
    public DateTime? EndDate { get; set; }
    public string? CronExpression { get; set; }
    public List<CampaignTargetFilterDto> TargetFilters { get; set; } = new();
}
```

### 5.2 CreateTriggerDto.cs

```csharp
public class CreateTriggerDto
{
    public int ProgramId { get; set; }
    public TriggerType TriggerType { get; set; }
    public int TemplateId { get; set; }
    public CampaignTargetType TargetType { get; set; }
    public CampaignFilterType FilterType { get; set; }
    public List<CampaignTargetFilterDto> TargetFilters { get; set; } = new();
}
```

### 5.3 CampaignTargetFilterDto.cs

```csharp
public class CampaignTargetFilterDto
{
    public string FilterCategory { get; set; } = "";  // AreaId, SpecialtyId, ClinicId, UserId
    public string FilterValue { get; set; } = "";
}
```

### 5.4 DTOs أخرى (تحتاج مراجعة)

<!-- TODO: Verify from code -->
- `TemplateDetailDto`
- `CampaignListDto`
- `TriggerListDto`
- `CampaignStatsDto`
- `AudiencePreviewDto`

---

## 6. الـ Controllers والـ Endpoints

### 6.1 NotificationTemplatesController

**المسار:** `Api.Web/Controllers/Notifications/NotificationTemplatesController.cs`

```
GET    /api/notification-templates              → GetAll
GET    /api/notification-templates/{id}         → GetById
POST   /api/notification-templates              → Create
PUT    /api/notification-templates/{id}         → Update
DELETE /api/notification-templates/{id}         → Delete (Soft Delete)
GET    /api/notification-templates/categories/available → GetAvailableCategories
GET    /api/notification-templates/subcategories?category= → GetSubCategories
```

### 6.2 NotificationCampaignsController

**المسار:** `Api.Web/Controllers/Notifications/NotificationCampaignsController.cs`

```
GET    /api/notification-campaigns              → GetAll
GET    /api/notification-campaigns/{id}         → GetById
POST   /api/notification-campaigns              → Create (يُنشئ Draft)
PUT    /api/notification-campaigns/{id}         → Update
DELETE /api/notification-campaigns/{id}         → Delete
POST   /api/notification-campaigns/{id}/activate → Activate (Draft → Active)
POST   /api/notification-campaigns/{id}/pause    → Pause (Active → Paused)
POST   /api/notification-campaigns/{id}/run-now  → RunNow (تنفيذ فوري)
POST   /api/notification-campaigns/{id}/execute  → Execute (Legacy)
```

### 6.3 NotificationTriggersController

**المسار:** `Api.Web/Controllers/Notifications/NotificationTriggersController.cs`

```
GET    /api/notification-triggers               → GetAll
GET    /api/notification-triggers/{id}          → GetById
POST   /api/notification-triggers               → Create
PUT    /api/notification-triggers/{id}          → Update
POST   /api/notification-triggers/{id}/toggle   → ToggleActive
DELETE /api/notification-triggers/{id}          → Delete
GET    /api/notification-triggers/stats         → GetStats
```

### 6.4 NotificationCampaignRunsController

**المسار:** `Api.Web/Controllers/Notifications/NotificationCampaignRunsController.cs`

```
GET    /api/notification-campaign-runs/by-campaign/{campaignId} → GetByCampaign
GET    /api/notification-campaign-runs/{id}     → GetById
GET    /api/notification-campaign-runs/stats    → GetStats
```

### 6.5 NotificationLookupsController

**المسار:** `Api.Web/Controllers/Notifications/NotificationLookupsController.cs`

```
GET    /api/notification-lookups/areas          → GetAreas
GET    /api/notification-lookups/specialties    → GetSpecialties
GET    /api/notification-lookups/clinics        → GetClinics
GET    /api/notification-lookups/users?targetType=&search= → GetUsers
```

### 6.6 NotificationAudienceController 🆕

**المسار:** `Api.Web/Controllers/Notifications/NotificationAudienceController.cs`

```
GET    /api/notification-audience/preview/{campaignId} → GetAudienceCount
```

**الوصف:** يرجع عدد الجمهور المستهدف لحملة معينة قبل تنفيذها.

**Implementation:**
```csharp
[HttpGet("preview/{campaignId}")]
public async Task<ActionResult<int>> GetAudienceCount(int campaignId, CancellationToken ct = default)
{
    var (orgId, orgType) = await _tenantService.GetCurrentTenantAsync();
    await using var db = await _dbFactory.CreateDbContextAsync(ct);
    
    var campaign = await db.NotificationCampaigns
        .Include(c => c.TargetFilters)
        .FirstOrDefaultAsync(c => c.Id == campaignId, ct);
    
    // ... TargetResolverService.ResolveAsync()
}
```

### 6.7 NotificationsController 🆕

**المسار:** `Api.Web/Controllers/NotificationsController.cs`

**الوصف:** Controller عام للإشعارات الفردية (In-App + Push + WebPush). مختلف تماماً عن Campaigns.

**Dependencies:**
```csharp
private readonly IGenericService<DeviceToken> _deviceTokenService;
private readonly IGenericService<Notification> _notificationService;
private readonly INotificationService _pushNotificationService;
private readonly ILogger<NotificationsController> _logger;
private readonly IDbContextFactoryService _dbFactory;
private readonly WebPushSenderService _webPushSenderService;
```

**Endpoints (تحتاج مراجعة):**
<!-- TODO: Verify from code -->
```
GET    /api/notifications                       → GetMyNotifications
POST   /api/notifications/register-device       → RegisterDeviceToken
POST   /api/notifications/{id}/mark-read        → MarkAsRead
```

---

## 7. الـ Services

### 7.1 الطبقة 1: Delivery Layer

#### 7.1.1 FirebaseNotificationService (FCM Push)

**المسار:** `RubikCare.Infrastructure/Services/FirebaseNotificationService.cs`

**الواجهة:** `INotificationService`

**المسؤولية:** إرسال Push Notifications عبر Firebase Cloud Messaging (FCM) للموبايل.

<!-- TODO: Verify from code — Methods الفعلية -->

#### 7.1.2 WebPushSenderService (Web Push)

**المسار:** `Api.Web/Services/WebPushSenderService.cs`

**المسؤولية:** إرسال Web Push Notifications للمتصفح (PWA).

**Method شائع:**
```csharp
public async Task SendToUserAsync(int userProfileId, string title, string message, string? targetUrl = null)
```

#### 7.1.3 NotificationService (In-App Notifications)

**المسار:** `RubikCare.Infrastructure/Services/NotificationService.cs`

**الواجهة:** `IMyNotificationService`

**المسؤولية:** إدارة الإشعارات الفردية داخل التطبيق (تُحفظ في جدول `Notifications`).

**Methods:**
```csharp
Task<int> GetUnreadCountAsync(int userProfileId);
Task<List<NotificationDto>> GetRecentAsync(int userProfileId, int count = 10);
Task MarkAsReadAsync(int notificationId);
// ... (تحتاج مراجعة)
```

**⚠️ ملاحظة:** اسم `IMyNotificationService` فيه "My" — لتمييزه عن `INotificationService` (الـ Push). **مهم جداً ما يحصلش لبس بين الاتنين.**

### 7.2 الطبقة 2: Orchestration Layer

#### 7.2.1 CampaignExecutionService

**المسار:** `RubikCare.Infrastructure/Services/Notifications/CampaignExecutionService.cs`

**الواجهة:** `ICampaignExecutionService`

**المسؤولية:** تنفيذ الحملة فعلياً.

**Dependencies:**
```csharp
private readonly IDbContextFactory<BusinessDbContext> _dbFactory;
private readonly ITargetResolverService _targetResolver;
private readonly ITemplateRendererService _templateRenderer;
private readonly INotificationService _pushService;
private readonly ILogger<CampaignExecutionService> _logger;
```

**Flow:**
```
1. جلب الحملة + Template (Include)
2. التحقق من Status == Active
3. TargetResolverService.ResolveAsync() → قائمة UserProfiles
4. لكل User:
   a. TemplateRendererService.Render(template, user) → نص مخصص
   b. _pushService.SendToUserAsync() → FCM
5. تسجيل Run في NotificationCampaignRuns
```

**Method رئيسي:**
```csharp
Task<int?> ExecuteAsync(int campaignId, string? triggerEventJson = null, CancellationToken ct = default);
```

#### 7.2.2 TargetResolverService

**المسار:** `RubikCare.Infrastructure/Services/Notifications/TargetResolverService.cs`

**الواجهة:** `ITargetResolverService`

**المسؤولية:** تحديد الجمهور بناءً على `TargetType` و `FilterType`.

**المنطق:**
```csharp
// TargetType = Patient + FilterType = All
//   → كل المرضى في البرنامج
// TargetType = Patient + FilterType = ByAreas
//   → المرضى في المناطق المحددة فقط
// TargetType = Pharmacy + FilterType = Individual
//   → صيدليات محددة بالـ ID
```

#### 7.2.3 TemplateRendererService

**المسار:** `RubikCare.Infrastructure/Services/Notifications/TemplateRendererService.cs`

**الواجهة:** `ITemplateRendererService`

**المسؤولية:** استبدال الـ Placeholders في الـ Template بالقيم الفعلية.

**مثال:**
```
Template: "مرحباً {PatientName}، تم تسجيلك في {ProgramName}"
User: { PatientName: "أحمد محمد", ProgramName: "دعم السكر" }
Result: "مرحباً أحمد محمد، تم تسجيلك في دعم السكر"
```

### 7.3 الطبقة 3: Execution Layer

#### 7.3.1 CampaignSchedulerJob (Background Job)

**المسار:** `RubikCare.Infrastructure/Jobs/Notification/CampaignSchedulerJob.cs`

**المسؤولية:**
- تشغيل دوري (Cron) للبحث عن الحملات المجدولة
- تنفيذ الحملات التي حان وقتها (`NextRunAt <= DateTime.UtcNow`)
- تحديث `NextRunAt` للحملات المتكررة

---

## 8. الـ UI Components

### 8.1 NotificationHub.razor (الصفحة الرئيسية)

**المسار:** `Rubikcare.Web/Components/Pages/Admin/Notifications/NotificationHub.razor`

**التبويبات (بالترتيب):**
1. 📝 **Templates** - القوالب
2. 📢 **Campaigns** - الحملات
3. ⚡ **Triggers** - الإشعارات التلقائية
4. 📊 **Runs Log** - سجل التنفيذ والإحصائيات

**المتغيرات الرئيسية:**
```csharp
private string _activeTab = "campaigns";  // التبويب الافتراضي
private List<CampaignListDto> _campaigns = new();
private List<TemplateDetailDto> _templates = new();
private List<TriggerListDto> _triggers = new();
private object? _stats;
private bool _statsLoaded = false;
```

### 8.2 CampaignWizardComponent.razor

**الخطوات:**
1. **Step 1 - Template:** اختيار القالب
2. **Step 2 - Target:** اختيار الجمهور (Patients/Pharmacies/Clinics/Doctors)
3. **Step 3 - Schedule:** Once أو Recurring
4. **Step 4 - Review:** مراجعة وحفظ

**⚠️ ملاحظة:** الـ Target في Campaign Wizard **مختلف** عن الـ Target في Template. الـ Template يحتوي فقط على النص، بينما الـ Campaign يحدد من سيستلم.

### 8.3 TriggerWizardComponent.razor

**الخطوات:**
1. **Step 1 - Event:** اختيار البرنامج + نوع الحدث + القالب
2. **Step 2 - Target:** اختيار الجمهور + الفلاتر
3. **Step 3 - Review:** مراجعة وحفظ

**أنواع الأحداث مع الأيقونات:**
| TriggerType | الاسم | الأيقونة | اللون |
|-------------|-------|----------|-------|
| PatientInvited | دعوة مريض | fa-user-plus | #3B82F6 |
| Enrolled | اشتراك في البرنامج | fa-user-check | #10B981 |
| MedicationDeleted | حذف دواء | fa-trash-alt | #EF4444 |
| MedicationNotTaken | عدم تناول دواء | fa-exclamation-triangle | #F59E0B |
| RepeatDispensation | صرف متكرر | fa-redo | #8B5CF6 |
| DispensationMissed | عدم صرف الدواء | fa-clock | #6B7280 |
| DoctorVisit | زيارة الطبيب | fa-stethoscope | #06B6D4 |
| VisitMissed | عدم الزيارة | fa-calendar-times | #EC4899 |

### 8.4 TemplatesTab / TriggersTab / RunsTab

كل تبويب مسؤول عن عرض وإدارة نوع معين من البيانات. (تحتاج مراجعة تفصيلية من الكود).

### 8.5 NotificationHubClientService

**المسار:** `Rubikcare.Web/Data/Services/NotificationHubClientService.cs`

**المسؤوليات:**
- إضافة Authorization Header تلقائياً
- إضافة X-Organization-Id Header
- التعامل مع الـ JSON responses
- Error handling و logging

**⚠️ نقطة مهمة:** جميع الدوال تستخدم `GetAsync<T>()` و `PostAsync<TRequest, TResponse>()` لضمان إضافة الـ Headers. الدوال التي تستخدم `_http.GetFromJsonAsync()` مباشرة **لن تعمل** لأنها لا تضيف الـ Authorization.

---

## 9. Use Cases

### UC-01: إنشاء قالب إشعار

**Actor:** Platform Admin / Pharma Company Admin  
**Precondition:** مسجل دخول، عنده صلاحية إنشاء Templates  
**Flow:**
1. المستخدم يفتح Notification Hub → Templates Tab
2. يضغط "New Template"
3. يملأ الحقول: Code, Name, Category, TitleAr/En, BodyAr/En, Placeholders
4. يضغط "Save"
5. النظام يستدعي `POST /api/notification-templates`
6. القالب يُحفظ في `NotificationTemplates`

**Postcondition:** القالب متاح للاستخدام في Campaigns و Triggers

### UC-02: إنشاء حملة يدوية

**Actor:** Pharma Company Admin  
**Precondition:** عنده قالب واحد على الأقل  
**Flow:**
1. Notification Hub → Campaigns Tab → "New Campaign"
2. Step 1: اختيار Template
3. Step 2: اختيار TargetType (Patient/Pharmacy/...) + FilterType
4. Step 3: اختيار Schedule (Once/Recurring)
5. Step 4: Review → Save
6. النظام يستدعي `POST /api/notification-campaigns`
7. الحملة تُحفظ كـ Draft

**Postcondition:** الحملة في حالة Draft، محتاجة Activate

### UC-03: تفعيل حملة

**Actor:** Pharma Company Admin  
**Precondition:** الحملة في حالة Draft  
**Flow:**
1. المستخدم يضغط زر Activate (▶)
2. النظام يستدعي `POST /api/notification-campaigns/{id}/activate`
3. الحملة تتحول لـ Active

**Postcondition:** الحملة جاهزة للتنفيذ

### UC-04: تنفيذ حملة فوري (Run Now)

**Actor:** Pharma Company Admin  
**Precondition:** الحملة في حالة Active  
**Flow:**
1. المستخدم يضغط زر Run Now (⚡)
2. النظام يستدعي `POST /api/notification-campaigns/{id}/run-now`
3. `CampaignExecutionService.ExecuteAsync()` يشتغل
4. Run جديد يُسجل في `NotificationCampaignRuns`

**Postcondition:** الإشعارات اتبعتت، Run مسجل

### UC-05: إنشاء Trigger

**Actor:** Pharma Company Admin  
**Precondition:** عنده Program + Template  
**Flow:**
1. Notification Hub → Triggers Tab → "New Trigger"
2. Step 1: اختيار Program + TriggerType + Template
3. Step 2: اختيار TargetType + FilterType
4. Step 3: Review → Save
5. النظام يستدعي `POST /api/notification-triggers`
6. الـ Trigger يتفعل تلقائياً

**Postcondition:** من الآن، أي حدث من النوع المحدد سيرسل الإشعار تلقائياً

### UC-06: تفعيل/إيقاف Trigger

**Actor:** Pharma Company Admin  
**Flow:**
1. المستخدم يضغط زر Toggle
2. النظام يستدعي `POST /api/notification-triggers/{id}/toggle`
3. `IsActive` يتبدل

**Postcondition:** الـ Trigger متوقف/مفعل

### UC-07: معاينة الجمهور (Audience Preview) 🆕

**Actor:** Pharma Company Admin  
**Precondition:** الحملة موجودة  
**Flow:**
1. المستخدم يضغط "Preview Audience"
2. النظام يستدعي `GET /api/notification-audience/preview/{campaignId}`
3. `TargetResolverService.ResolveAsync()` يشتغل
4. النظام يرجع عدد الجمهور

**Postcondition:** المستخدم يعرف كام شخص هيستلم قبل ما ينفذ

### UC-08: استقبال إشعار In-App

**Actor:** Patient / Pharmacy / Clinic  
**Flow:**
1. المستخدم يفتح التطبيق
2. النظام يستدعي `GET /api/notifications` (عبر NotificationsController)
3. `IMyNotificationService.GetRecentAsync()` يرجع آخر 10 إشعارات
4. المستخدم يشوف الإشعارات في قائمة

**Postcondition:** الإشعارات ظاهرة، `IsRead` لسه false

### UC-09: استقبال Push (FCM)

**Actor:** Patient (Mobile)  
**Flow:**
1. المريض يسجل DeviceToken عبر `POST /api/notifications/register-device`
2. Token يُحفظ في `DeviceTokens`
3. عند إرسال حملة → `FirebaseNotificationService.SendToUserAsync()` → FCM
4. الإشعار يوصل للموبايل

**Postcondition:** الإشعار ظاهر في شريط الإشعارات

### UC-10: استقبال Web Push

**Actor:** Patient (PWA)  
**Flow:**
1. المستخدم يوافق على Web Push في المتصفح
2. Subscription يُحفظ
3. عند إرسال حملة → `WebPushSenderService.SendToUserAsync()`
4. الإشعار يوصل للمتصفح

**Postcondition:** الإشعار ظاهر في المتصفح

---

## 10. Error Handling Patterns

### 10.1 Blazor → API

```csharp
private async Task LoadDataAsync()
{
    _isLoading = true;
    StateHasChanged();  // ⭐ إجبار الرسم
    
    try
    {
        var response = await HubService.GetCampaignsAsync();
        _campaigns = response ?? new List<CampaignListDto>();  // ⭐ Null-safety
    }
    catch (Exception ex)
    {
        System.Diagnostics.Debug.WriteLine($"❌ LoadDataAsync error: {ex.Message}");
        _campaigns = new List<CampaignListDto>();  // ⭐ ضمان عدم انهيار الواجهة
    }
    finally
    {
        _isLoading = false;
        StateHasChanged();  // ⭐ إجبار الرسم دائماً
    }
}
```

### 10.2 API → Service

```csharp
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
```

### 10.3 Service → DB

```csharp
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
```

### 10.4 FCM/WebPush Failures

<!-- TODO: Verify from code — كيف يتم التعامل مع فشل الإرسال -->

**المتوقع:**
- فشل إرسال لـ user واحد → يُسجل في `NotificationCampaignRun.ErrorsJson`
- الحملة تكمل لباقي المستخدمين
- `FailedCount` يزيد
- `Status` = `PARTIAL` لو فيه فشل جزئي

### 10.5 حالات الخطأ الشائعة

| الحالة | السبب | الحل |
|--------|-------|------|
| `Invalid column name 'NotificationTemplateTemplateID'` | EF Core يولّد عمود وهمي | راجع `BusinessDbContext.cs` — `.WithMany(t => t.Campaigns)` |
| `401 Unauthorized` | Authorization Header مش موجود | استخدم `GetAsync<T>()` مش `_http.GetFromJsonAsync()` |
| `JsonElement` error | Controller يرجع رقم مباشر | تحقق من `JsonValueKind.Number` vs `JsonValueKind.Object` |
| زر Activate/RunNow لا يعمل | Endpoints مش موجودة | أضف `[HttpPost("{id}/activate")]` |
| Analytics لا تعرض بيانات | `_stats` مش بيتحمل | أضف `await LoadStatsAsync()` في `LoadAllDataAsync` |
| `PendingModelChangesWarning` | تغييرات في Model بدون Migration | `Add-Migration` + `Update-Database` |
| Campaign يُنشأ كـ Draft دائماً | `CreateCampaignDto` مفيش فيه `Status` | **سلوك صحيح** — Flow: Create → Draft → Activate |
| Blazor WebSocket disconnect | Timeout | `withServerTimeout(60000)` + `withKeepAliveInterval(15000)` |
| شاشة بيضاء في MAUI | استثناء صامت في Blazor | `try/catch/finally` + `StateHasChanged()` |

---

## 11. Testing Checklist

### 11.1 ✅ Tested (مؤكد)

- [x] `NotificationTemplates` CRUD (عبر API)
- [x] `NotificationCampaigns` CRUD
- [x] `NotificationTriggers` CRUD
- [x] Activate/Pause Campaign
- [x] Run Now Campaign
- [x] `NotificationTemplateTemplateID` اتحذف (تم التحقق من الـ Snapshot)
- [x] `NotificationCampaign.TriggerType` لسه `[NotMapped]` (تم التحقق)
- [x] `NotificationTrigger` Navigation Properties موجودة
- [x] `CampaignTargetFilter` بيخدم Campaigns و Triggers

### 11.2 ⏳ Not Tested (محتاج اختبار)

- [ ] **Audience Preview** (`/preview/{campaignId}`) — Endpoint جديد، مش متأكد إنه مختبر
- [ ] **In-App Notifications** (`IMyNotificationService`) — هل بيشتغل فعلاً؟
- [ ] **FCM Push** (`FirebaseNotificationService`) — هل بيوصل فعلاً للموبايل؟
- [ ] **Web Push** (`WebPushSenderService`) — هل بيوصل للمتصفح؟
- [ ] **CampaignSchedulerJob** — هل بيشتغل في الخلفية؟
- [ ] **TemplateRendererService** — استبدال Placeholders
- [ ] **TargetResolverService** — الفلاتر (Areas/Specialties/Clinics/Users)
- [ ] **Tenant Isolation** — هل كل org بيشوف بياناته بس؟
- [ ] **NotificationsController** — إدارة DeviceTokens
- [ ] **Trigger Execution** — هل الـ Trigger بيشتغل فعلاً لما الحدث يحصل؟

### 11.3 ❌ Failed / Broken (مشاكل معروفة)

- [ ] **Build فاشل** — `ClinicControllerTests.cs` (error CS0246: 'ClinicController' not found)
  - **السبب:** Controller قديم اتشال أو اتغير اسمه
  - **الحل:** إصلاح منفصل (مش في نطاق Notification Center)
  
- [ ] **Warnings كتير** في Mobile (MVVMTK0034) — مش مؤثرة بس بتزعج

### 11.4 Checklist اختبار يدوي (للمستقبل)

- [ ] إنشاء Template جديد → يظهر في القائمة
- [ ] إنشاء Campaign → يكون Draft
- [ ] Activate Campaign → Status = Active
- [ ] Run Now → Run جديد في Runs Tab
- [ ] إنشاء Trigger → IsActive = true
- [ ] Toggle Trigger → IsActive يتبدل
- [ ] Preview Audience → عدد صحيح
- [ ] استقبال In-App Notification (بعد حملة)
- [ ] استقبال FCM Push (موبايل)
- [ ] استقبال Web Push (متصفح)

---

## 12. Lessons Learned

### 12.1 أنماط فاشلة يجب تجنبها ❌

```csharp
// ❌ خطأ - سي失败 بصمت في MAUI
@inject IApiService ApiService

// ✅ صحيح
[Parameter] public IApiService? ApiService { get; set; }
```

```csharp
// ❌ خطأ - لن يعمل الزر
blazorWebView.RootComponents.Add(new RootComponent
{
    ComponentType = typeof(MyComponent)
    // Parameters ناقصة
});

// ✅ صحيح
blazorWebView.RootComponents.Add(new RootComponent
{
    ComponentType = typeof(MyComponent),
    Parameters = new Dictionary<string, object?>
    {
        { "OnButtonClick", EventCallback.Factory.Create(this, async () => { ... }) }
    }
});
```

```csharp
// ❌ خطأ - Authorization Header مش هيتبعت
return await _http.GetFromJsonAsync<List<TriggerListDto>>("api/notification-triggers");

// ✅ صحيح
return await GetAsync<List<TriggerListDto>>("api/notification-triggers");
```

### 12.2 أنماط صحيحة ✅

```csharp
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
```

### 12.3 قرارات تقنية (ADR مختصرة)

| القرار | السبب | البديل المرفوض |
|--------|-------|----------------|
| `[NotMapped] TriggerType` في `NotificationCampaign` | TriggerType بيخص `NotificationTrigger` مش Campaign | إضافته كـ column → تكرار |
| `CampaignTargetFilter.NotificationTriggerId` nullable | نفس الجدول يخدم Campaigns و Triggers | جدولين منفصلين → تعقيد |
| `IMyNotificationService` (In-App) منفصل عن `INotificationService` (Push) | فصل المسؤوليات | Interface واحد → لبس |
| `NotificationAudienceController` منفصل | Preview query مختلف عن CRUD | إضافته لـ CampaignsController → انتفاخ |
| `CampaignStatus.Draft` افتراضي | أمان — ما ينفعش تنفيذ حملة غلط | Active افتراضي → خطر |

---

## 13. Troubleshooting Playbook

### 13.1 الأخطاء المعروفة (8 أخطاء من الوثيقة القديمة + الجديد)

#### ❌ المشكلة 1: `Invalid column name 'NotificationTemplateTemplateID'`

**السبب:** EF Core يولّد عمود وهمي بسبب عدم ربط الـ Inverse Navigation.

**الحل:**
```csharp
// في BusinessDbContext.cs
entity.HasOne(e => e.Template)
      .WithMany(t => t.Campaigns)  // ✅ ربط الـ Inverse
      .HasForeignKey(e => e.TemplateId);
```

**التحقق:**
```sql
SELECT COLUMN_NAME FROM INFORMATION_SCHEMA.COLUMNS 
WHERE TABLE_NAME = 'NotificationCampaigns' 
AND COLUMN_NAME = 'NotificationTemplateTemplateID';
-- يجب أن يُرجع 0 صفوف
```

**✅ الحالة:** اتحلت في `FixNotificationCampaignConfiguration` (12/2/2026)

#### ❌ المشكلة 2: `401 Unauthorized` عند جلب الـ Triggers

**السبب:** `GetTriggersAsync` لا يرسل Authorization Header.

**الحل:**
```csharp
// ❌ خطأ
return await _http.GetFromJsonAsync<List<TriggerListDto>>("api/notification-triggers");

// ✅ صحيح
return await GetAsync<List<TriggerListDto>>("api/notification-triggers");
```

#### ❌ المشكلة 3: `JsonElement` error عند حفظ Campaign

**السبب:** الـ Controller يرجع رقم مباشر (`Ok(campaign.Id)`) وليس object.

**الحل:**
```csharp
public async Task<int> CreateCampaignAsync(CreateCampaignDto dto)
{
    var result = await PostAsync<CreateCampaignDto, JsonElement>("api/notification-campaigns", dto);
    
    if (result.ValueKind == JsonValueKind.Number)
        return result.GetInt32();
    
    if (result.ValueKind == JsonValueKind.Object && result.TryGetProperty("campaignID", out var id))
        return id.GetInt32();
    
    return 0;
}
```

#### ❌ المشكلة 4: زر التشغيل (▶) لا يعمل

**السبب:** Endpoints `/activate` و `/run-now` غير موجودة.

**الحل:** إضافة الدوال في `NotificationCampaignsController.cs`:
```csharp
[HttpPost("{id}/activate")]
public async Task<IActionResult> Activate(int id, CancellationToken ct = default) { ... }

[HttpPost("{id}/pause")]
public async Task<IActionResult> Pause(int id, CancellationToken ct = default) { ... }

[HttpPost("{id}/run-now")]
public async Task<IActionResult> RunNow(int id, CancellationToken ct = default) { ... }
```

#### ❌ المشكلة 5: Analytics لا تعرض بيانات

**السبب:** `_stats` لا يتم تحميله.

**الحل:**
```csharp
// في LoadAllDataAsync
await LoadStatsAsync();

// دالة LoadStatsAsync
private async Task LoadStatsAsync()
{
    _stats = await HubService.GetStatsAsync();
    _statsLoaded = true;
}
```

#### ❌ المشكلة 6: `PendingModelChangesWarning`

**السبب:** تغييرات في Model بدون Migration.

**الحل:**
```powershell
Add-Migration FixModelChanges -Project RubikCare.Infrastructure
Update-Database -Project RubikCare.Infrastructure
```

#### ❌ المشكلة 7: Campaign يُنشأ كـ Draft دائماً

**السبب:** `CreateCampaignDto` لا يحتوي على `Status`.

**الحل:** هذا **سلوك صحيح** — يجب أن يكون Draft أولاً ثم يُفعّل يدوياً.

**Flow الصحيح:**
```
Create → Draft → Activate → Active → Run Now → Executed
```

#### ❌ المشكلة 8: Blazor WebSocket disconnect

**السبب:** Timeout أو مشكلة في الاتصال.

**الحل:**
```javascript
// في blazor.web.js configuration
Blazor.start({
    configureSignalR: function (builder) {
        builder.withServerTimeout(60000);  // 60 ثانية
        builder.withKeepAliveInterval(15000);  // 15 ثانية
    }
});
```

#### 🆕 المشكلة 9: `ClinicControllerTests` Build Error

**السبب:** `error CS0246: The type or namespace name 'ClinicController' could not be found`

**الحل:**
- إما نشيل الـ test (`RubikCare.Tests/Api/ClinicControllerTests.cs`)
- أو نضيف `using` للـ namespace الصحيح
- **مش في نطاق Notification Center** — إصلاح منفصل

### 13.2 أوامر التشخيص (PowerShell + SQL)

#### PowerShell — فحص الملفات

```powershell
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
Get-ChildItem -Recurse -Filter "*.cs" | Select-String -Pattern "NotificationTemplateTemplateID" | Select-Object Path, LineNumber, Line

# قائمة الـ Migrations
Get-ChildItem -Path "RubikCare.Infrastructure\Migrations" -Filter "*.cs" | Where-Object { $_.Name -notlike "*.Designer.cs" } | Select-Object Name, LastWriteTime
```

#### SQL — فحص قاعدة البيانات

```sql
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

-- 2. فحص الحملات النشطة
SELECT Id, Name, Status, CampaignType, NextRunAt, CreatedDate
FROM NotificationCampaigns
WHERE Status = 1  -- Active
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

-- 6. فحص الـ Columns في NotificationCampaigns
SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE
FROM INFORMATION_SCHEMA.COLUMNS
WHERE TABLE_NAME = 'NotificationCampaigns'
ORDER BY ORDINAL_POSITION;

-- 7. فحص الـ Foreign Keys
SELECT 
    fk.name AS FK_Name,
    tp.name AS ParentTable,
    cp.name AS ParentColumn,
    tr.name AS ReferencedTable,
    cr.name AS ReferencedColumn
FROM sys.foreign_keys fk
INNER JOIN sys.tables tp ON fk.parent_object_id = tp.object_id
INNER JOIN sys.tables tr ON fk.referenced_object_id = tr.object_id
INNER JOIN sys.foreign_key_columns fkc ON fk.object_id = fkc.constraint_object_id
INNER JOIN sys.columns cp ON fkc.parent_column_id = cp.column_id AND cp.object_id = tp.object_id
INNER JOIN sys.columns cr ON fkc.referenced_column_id = cr.column_id AND cr.object_id = tr.object_id
WHERE tp.name IN ('NotificationCampaigns', 'NotificationTriggers', 'NotificationTemplates')
ORDER BY tp.name;
```

#### فحص الـ API

```powershell
# Templates
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-templates" -Method GET -Headers @{ "Authorization" = "Bearer YOUR_TOKEN" }

# Campaigns
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-campaigns" -Method GET

# Triggers
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-triggers" -Method GET

# Stats
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-campaign-runs/stats" -Method GET

# Audience Preview 🆕
Invoke-RestMethod -Uri "http://localhost:5235/api/notification-audience/preview/1" -Method GET
```

---

## 14. Change Log + Next Steps

### 14.1 Change Log

| الإصدار | التاريخ | التغييرات |
|---------|---------|-----------|
| 1.0 | 2026-12-03 (الوثيقة القديمة) | الإصدار الأولي — 14 جزء |
| **2.0** | **2026-12-03** | **تحديث شامل:** 3 طبقات (Delivery/Orchestration/Execution) + `NotificationAudienceController` + `NotificationsController` + In-App Notifications + FCM + Web Push + Use Cases (10) + Error Handling Patterns + Testing Checklist + Lessons Learned + Troubleshooting Playbook محدّث |

### 14.2 ما تم إنجازه ✅ (محدّث)

#### Database & Migrations
- [x] إنشاء جداول NotificationTemplates, NotificationCampaigns, NotificationCampaignRuns
- [x] إنشاء جداول NotificationTriggers, NotificationTriggerLogs
- [x] إنشاء جدول CampaignTargetFilters (مع `NotificationTriggerId` nullable)
- [x] إصلاح مشكلة `NotificationTemplateTemplateID` (اتحذف نهائياً في `FixNotificationCampaignConfiguration`)
- [x] `TriggerType` لسه `[NotMapped]` في `NotificationCampaign` (صح)
- [x] إصلاح Template Inverse Navigation (`WithMany(t => t.Campaigns)`)
- [x] تطبيق جميع الـ Migrations بنجاح (آخر واحدة: `20261202090958_FixNotificationCampaignConfiguration`)

#### API Controllers (7 Controllers)
- [x] NotificationTemplatesController (CRUD كامل)
- [x] NotificationCampaignsController (CRUD + Activate/Pause/RunNow)
- [x] NotificationTriggersController (CRUD + Toggle)
- [x] NotificationCampaignRunsController (Stats + ByCampaign)
- [x] NotificationLookupsController (Areas/Specialties/Clinics/Users)
- [x] **NotificationAudienceController** (Preview Audience) 🆕
- [x] **NotificationsController** (Individual Notifications: DeviceTokens + In-App) 🆕

#### Services (الطبقات الثلاث)
- [x] **FirebaseNotificationService** (FCM Push) 🆕
- [x] **WebPushSenderService** (Web Push) 🆕
- [x] **NotificationService** (In-App, `IMyNotificationService`) 🆕
- [x] CampaignExecutionService
- [x] TargetResolverService
- [x] TemplateRendererService
- [x] CampaignSchedulerJob

#### Blazor UI
- [x] NotificationHub.razor مع 4 تبويبات
- [x] CampaignWizardComponent (4 خطوات)
- [x] TriggerWizardComponent (3 خطوات)
- [x] TemplatesTab, TriggersTab, RunsTab
- [x] إزالة Trigger من Campaign Wizard Schedule
- [x] إعادة ترتيب التبويبات (Templates → Campaigns → Triggers → Runs)

#### Fixes
- [x] إصلاح Authorization Header في GetTriggersAsync
- [x] إصلاح JsonElement parsing (Number vs Object)
- [x] إصلاح GetStatsValue (PascalCase vs camelCase)
- [x] إصلاح Analytics/Runs Log

### 14.3 ما لم يُنجز بعد 🔄 (محدّث)

#### UI/UX Improvements
- [ ] Empty States ذكية
- [ ] Tooltips عند التبويبات
- [ ] Quick Start Guide
- [ ] ألوان مميزة لكل تبويب
- [ ] Badges للعدد في كل تبويب
- [ ] Animations
- [ ] Responsive Design

#### Testing & Quality
- [ ] **Unit Tests** للـ Services
- [ ] **Integration Tests** للـ API
- [ ] **E2E Tests** للـ UI
- [ ] **Load Testing** للـ Campaign Execution
- [ ] **Security Audit**
- [ ] **اختبار FCM Push** فعلياً على موبايل
- [ ] **اختبار Web Push** فعلياً على متصفح
- [ ] **اختبار In-App Notifications** فعلياً
- [ ] **اختبار Trigger Execution** (لما حدث يحصل)

#### Features متقدمة
- [ ] Bulk Actions (تفعيل/إيقاف/حذف متعدد)
- [ ] Campaign Duplication
- [ ] Export/Import Templates (JSON/CSV)
- [ ] Template Preview
- [ ] Campaign Analytics (رسوم بيانية)
- [ ] A/B Testing
- [ ] Segmentation Advanced
- [ ] Personalization Engine
- [ ] Delivery Reports
- [ ] Unsubscribe Management

#### Triggers Enhancements
- [ ] أيقونات ملونة للأحداث (تم تحضير الألوان لكن لم تُطبق)
- [ ] Preview للـ Trigger قبل الحفظ
- [ ] Test Trigger (إرسال تجريبي)

#### Documentation
- [ ] API Documentation (Swagger/OpenAPI)
- [ ] User Manual
- [ ] Admin Guide
- [ ] Deployment Guide

#### مشاكل معروفة (خارج النطاق)
- [ ] **Build فاشل** — `ClinicControllerTests.cs` (error CS0246)
- [ ] **Warnings كتير** في Mobile (MVVMTK0034) — مش مؤثرة

### 14.4 Roadmap (مقترح)

| الأولوية | المهمة | التقدير |
|----------|--------|---------|
| 🔴 1 | إصلاح Build (`ClinicControllerTests`) | 30 دقيقة |
| 🔴 2 | اختبار FCM + Web Push + In-App فعلياً | 1-2 يوم |
| 🟡 3 | Testing Checklist كامل (11.4) | 2-3 أيام |
| 🟡 4 | UI/UX Improvements | 1-2 يوم |
| 🟡 5 | Trigger Wizard Enhancement | 1 يوم |
| 🟢 6 | Campaign Features (Bulk/Duplicate/Export) | 2-3 أيام |
| 🟢 7 | Production Deployment | 1-2 يوم |

---

## 📞 معلومات الاتصال والدعم

### 👨‍💻 المطور الرئيسي
- **الاسم:** يوسف شادي
- **الدور:** المطور والمتحدث الرسمي للفريق
- **المشروع:** RubikCare — منصة إدارة برامج دعم المرضى (PSP)
- **البلد:** مصر

### 🛠️ بيئة التطوير
- **.NET:** 10
- **IDE:** VS.NET 2026
- **UI Framework:** Blazor Server + .NET MAUI
- **Architecture:** Clean Architecture
- **Database:** SQL Server (RubikCare_Dev_V2)

### 📂 المسارات المهمة
```
المشروع: C:\Users\shady\source\repos\Rubikans-Egy\Rubikcare.Full.Migration\
الـ API: Api.Web
الـ UI: Rubikcare.Web
الـ Domain: RubikCare.Domain
الـ Application: RubikCare.Application
الـ Infrastructure: RubikCare.Infrastructure
```

### 🌐 الـ Ports
- **Blazor UI:** localhost:5067
- **API:** localhost:5235
- **SQL Server:** 161.97.105.83\RUBICKCARE

---

## 📝 ملاحظات ختامية

### 💡 نصائح للمطور الجديد

1. **افهم الطبقات الثلاث** (Delivery / Orchestration / Execution) قبل أي كود
2. **ما تخلطش** بين `INotificationService` (Push) و `IMyNotificationService` (In-App)
3. **استخدم الـ Commands** في قسم Troubleshooting
4. **اتبع الـ Workflow** (Create → Draft → Activate → Run)
5. **اختبر كل تغيير** محلياً قبل النشر
6. **وثّق كل قرار تقني** في الـ Code Comments

### ⚠️ تحذيرات مهمة

1. **لا تحذف Migrations** مطبقة على Production
2. **لا تعدل الـ Schema** مباشرة في DB — استخدم Migrations
3. **لا تضع Secrets** في الـ Code — استخدم User Secrets أو Environment Variables
4. **لا تنسى الـ Authorization** في الـ Endpoints الجديدة
5. **لا تهمل الـ Logging** — مهم جداً للتشخيص
6. **`NotificationCampaign.TriggerType` لسه `[NotMapped]`** — ما تحاولش تحفظه في DB

### 🎓 مصادر للتعلم

- **EF Core:** https://learn.microsoft.com/ef/core
- **Blazor Server:** https://learn.microsoft.com/aspnet/core/blazor
- **Clean Architecture:** https://github.com/jasontaylordev/CleanArchitecture
- **ASP.NET Core:** https://learn.microsoft.com/aspnet/core
- **Firebase Cloud Messaging:** https://firebase.google.com/docs/cloud-messaging

---

## 🏁 الخلاصة

**Notification Center** هو نظام متكامل وناضج يدير **3 طبقات** من الإشعارات:

1. **Delivery** (FCM + Web Push + In-App)
2. **Orchestration** (Templates + Campaigns + Triggers)
3. **Execution** (Target Resolution + Rendering + Delivery)

**الحالة الحالية:** ✅ **Production-Ready للاستخدام الأساسي**

**لكن** هناك **مشاكل معروفة** (Build فاشل بسبب `ClinicControllerTests` — خارج النطاق) و**نواقص** (Testing, UI/UX, Features متقدمة).

---

**📅 تاريخ آخر تحديث:** 2026-12-03  
**👤 آخر محدث:** يوسف شادي  
**📌 الإصدار:** v2.0.0  
**📚 المرجع:** B2C Documentation Style

---

*هذه الوثيقة حية ومستمرة — سيتم تحديثها مع كل تطور في المشروع.*

**نهاية الوثيقة ✅**
```

---

## 📌 ملاحظات على الوثيقة

### ✅ ما تم توثيقه بدقة (من الكود الفعلي):
- الجداول الـ 5 + Schema الفعلي (من Snapshot)
- الـ Entities الفعلية (من قراءة الملفات)
- الـ Controllers الـ 7 (من PowerShell)
- الـ Services (Delivery/Orchestration/Execution)
- الفروق بين الوثيقة القديمة والكود

### ⚠️ ما يحتاج مراجعة منك (موسوم بـ `<!-- TODO -->`):
1. الحقول الفعلية لجدول `Notifications` (In-App)
2. الحقول الفعلية لجدول `DeviceTokens`
3. Methods الفعلية لـ `FirebaseNotificationService`
4. Endpoints الفعلية لـ `NotificationsController`
5. DTOs الأخرى (`TemplateDetailDto`, `CampaignListDto`, `TriggerListDto`, `CampaignStatsDto`, `AudiencePreviewDto`)

### 🔴 ما لم أتحقق منه (يحتاج اختبار):
- FCM Push فعلياً
- Web Push فعلياً
- In-App Notifications فعلياً
- Trigger Execution فعلياً
- CampaignSchedulerJob فعلياً

---
