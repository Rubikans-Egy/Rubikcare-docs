
# 02 — POSTGRESQL MIGRATION (الترحيل من SQL Server إلى PostgreSQL)

**الإصدار:** 1.0
**آخر تحديث:** 2026-12-22
**الحالة:** 🟡 قيد التنفيذ (البنية + 27 جدولاً منقولة)
**الجمهور:** فريق التطوير + DevOps + AI Assistants
**الفرع:** `feature/postgresql-migration`
**المرجع:** يُقرأ قبل أي متابعة لترحيل البيانات أو تعديل إعدادات الاتصال

---

## 📌 مقدمة

### لماذا الترحيل؟

المشروع يعتمد على SQL Server، ومع نمو حجم البيانات (أكثر من 200 جدول وبيانات تجريبية كثيفة)، تصبح تكلفة الترخيص عبئاً كبيراً. PostgreSQL مجاني من حيث ترخيص المحرك، ويدعم EF Core رسمياً عبر `Npgsql.EntityFrameworkCore.PostgreSQL`، ولا توجد رسوم حسب النواة أو المستخدم.

### الوضع الحالي

- **البنية (Schema):** مكتملة بالكامل على PostgreSQL 18.7 (130 جدولاً في `RubikCare_Dev_V2` على الخادم `161.97.105.83`).
- **البيانات:** 27 جدولاً منقولاً (Identity + Seeding + المنظمات + الأدوية).
- **التطبيق:** `Api.Web` يعمل محلياً على PostgreSQL ويسجل الدخول بنجاح.
- **SQL Server القديم:** لم يُمس؛ ما زال يعمل في الفرع الرئيسي.

### مبادئ الترحيل المعتمدة

1. **Code First صارم:** البنية تُنشأ من EF Core Migration، وليس يدوياً.
2. **فصل البنية عن البيانات:** Migration ينشئ الجداول، ثم `\copy` ينقل البيانات.
3. **التحقق قبل كل خطوة:** عدد الحقول في CSV يجب أن يطابق عدد أعمدة PostgreSQL.
4. **الترتيب الإجباري:** Identity → Seeding → الجداول المحورية → الجداول التابعة.
5. **تعطيل فحص المفاتيح الأجنبية مؤقتاً** أثناء الاستيراد، ثم إعادة تفعيله.
6. **ضبط التسلسلات (Sequences)** بعد كل جدول يحتوي على عمود IDENTITY.

---

## 🛠️ ما تم إنجازه

### 1. البيئة المحلية (جهاز التطوير)

- تثبيت PostgreSQL 18.7 على `E:\Program Files\PostgreSQL\18`.
- المنفذ الافتراضي `5432`.
- المستخدم الفائق `postgres`.
- Locale: `en-US` (BCP-47) — تم تجنب `English_United States.1252` لأنها تسبب مشاكل Collation على Windows.
- `listen_addresses = '*'` في `postgresql.conf`.
- `pg_hba.conf`: إضافة `host all all 0.0.0.0/0 scram-sha-256` في نهاية الملف.
- فتح المنفذ 5432 في Windows Firewall.

### 2. الخادم (161.97.105.83)

- تثبيت PostgreSQL 18.7 على المسار الافتراضي.
- نفس الإعدادات (المنفذ 5432، المستخدم `postgres`).
- فتح المنفذ في Windows Firewall عبر PowerShell:
  ```powershell
  New-NetFirewallRule -DisplayName "PostgreSQL 5432" -Direction Inbound -LocalPort 5432 -Protocol TCP -Action Allow
  ```
- إنشاء قاعدة البيانات `RubikCare_Dev_V2`.
- التأكد من الاتصال عن بُعد عبر `Test-NetConnection 161.97.105.83 -Port 5432` → `TcpTestSucceeded : True`.

### 3. تعديلات الكود (الفرع `feature/postgresql-migration`)

#### 3.1 الحزم

- إزالة `Microsoft.EntityFrameworkCore.SqlServer` من `RubikCare.Infrastructure`.
- إضافة `Npgsql.EntityFrameworkCore.PostgreSQL` **إصدار 10.x** (وليس 11.0.0 لأنه يتطلب .NET 11).
- إضافة `Hangfire.PostgreSql` في `Api.Web`.

#### 3.2 المزوّد

- استبدال `UseSqlServer` بـ `UseNpgsql` في:
  - `InfrastructureExtensions.cs`
  - `DesignTimeDbContextFactory.cs`
- إضافة `SetPostgresVersion(18, 7)`.

#### 3.3 التوافق مع الأنواع

- **`nvarchar` → `varchar`/`text`:** استبدال `[Column(TypeName = "nvarchar(...)")]` بـ `[MaxLength(...)]` أو `varchar`.
- **`GETUTCDATE()` / `GETDATE()` → `now()`:** في `BusinessDbContext.cs` (36 موضعاً).
- **الأقواس المربعة في الفهارس وقيود CHECK:** استبدال `[Column]` بـ `\"Column\"` (مع الهروب في C#).
- **Boolean = 1/0:** استبدال `\"IsActive\" = 1` بـ `\"IsActive\" = true`، و `= 0` بـ `= false`.
- **DateTime:** إضافة `AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true);` في بداية `Program.cs` (لأن الكود القديم يستخدم `DateTime.Now` / `DateTimeKind.Unspecified`).

#### 3.4 Hangfire

- استبدال `UseSqlServerStorage` بـ `UsePostgreSqlStorage(options => options.UseNpgsqlConnection(...))`.
- تم إنشاء مخطط `hangfire` تلقائياً عند أول تشغيل.

#### 3.5 LocalizationController

- إصلاح `foreach (var entry in mc)` على `MemoryCache` باستخدام `mc.Keys` (متاح في .NET 9+).

#### 3.6 الترحيلات (Migrations)

- حذف مجلد `Migrations` القديم بالكامل.
- إنشاء `InitialPostgres` جديد.
- تطبيق `dotnet ef database update` على `RubikCare_Dev_V2`.

#### 3.7 الإعدادات

- `Api.Web\appsettings.Secrets.json`: تحديث `DefaultConnection` بصيغة PostgreSQL:
  ```json
  "DefaultConnection": "Host=161.97.105.83;Port=5432;Database=RubikCare_Dev_V2;Username=postgres;Password=***;Include Error Detail=true"
  ```
- التطبيق يعمل محلياً، وتطبيق MAUI يتصل بـ `http://192.168.1.30:5235` (تم تغيير BaseUrl محلياً).

---

## ✅ الجداول المنقولة (27 جدولاً)

### مجموعة Identity (6 جداول)

| الجدول | الصفوف |
|---|---|
| `AspNetUsers` | 59 |
| `AspNetRoles` | 4 |
| `UserProfiles` | 56 |
| `AspNetUserRoles` | 75 |
| `AspNetUserClaims` | 12 |
| `AspNetUserLogins` | 9 |

### مجموعة Seeding (16 جدولاً)

| الجدول | الصفوف |
|---|---|
| `PaymentMethods` | 3 |
| `PSPActivityTypes` | 14 |
| `ServiceCategories` | 26 |
| `SubscriptionPlans` | 1 |
| `PlanServices` | 1 |
| `ServiceProducts` | 7 |
| `OrganizationSubscriptions` | 1 |
| `Resources` | 6,201 |
| `SystemMenus` | 7 |
| `MenuItems` | 51 |
| `MenuAssignments` | 9 |
| `PSPProgramPointTransactionTypes` | 9 |
| `PSPProgramPointRedeemStatuses` | 8 |
| `PointBeneficiaryTypes` | 6 |
| `PointSystemTypes` | 5 |
| `PointSystemTypeOrganizationTypes` | 5 |
| `PointSystemTypeBeneficiaryTypes` | 12 |

### مجموعة المنظمات والأدوية (4 جداول)

| الجدول | الصفوف |
|---|---|
| `Organizations` | 1,263 |
| `OrgMemberships` | 81 |
| `Medications` | 17,620 |
| `PharmaCompanyMedications` | 17,623 |

---

## 🧩 الأنماط الناجحة

### نمط التصدير (SQL Server → CSV)

**الطريقة المعتمدة:** PowerShell مع `SqlClient` و `StreamWriter` (وليس `sqlcmd -s ","`).

السبب: `sqlcmd` لا يحيط الحقول بعلامات تنصيص تلقائياً، فتنكسر البيانات التي تحتوي على فواصل أو علامات تنصيص. كما أن `-f 65001` يضيف BOM في بداية الملف.

```powershell
$connStr = "Server=161.97.105.83\RUBICKCARE;Database=RubikCare_Dev_V2;User Id=RubikansAdmin;Password=***;TrustServerCertificate=True;"
$conn = New-Object System.Data.SqlClient.SqlConnection $connStr
$conn.Open()
$cmd = $conn.CreateCommand()
$cmd.CommandText = "SELECT ... FROM TableName"
$reader = $cmd.ExecuteReader()
$sw = New-Object System.IO.StreamWriter("C:\RC\Migration\TableName.csv", $false, (New-Object System.Text.UTF8Encoding($false)))
while ($reader.Read()) {
    $fields = @()
    for ($i = 0; $i -lt $reader.FieldCount; $i++) {
        if ($reader.IsDBNull($i)) { $fields += "NULL" }
        else {
            $val = $reader.GetValue($i).ToString()
            $val = $val.Replace('"', '""')
            $fields += '"' + $val + '"'
        }
    }
    $sw.WriteLine(($fields -join ","))
}
$sw.Close(); $reader.Close(); $conn.Close()
```

**ملاحظات:**
- `New-Object System.Text.UTF8Encoding($false)` يكتب UTF-8 بدون BOM.
- القيم الفارغة تُكتب كـ `NULL` (بدون علامات تنصيص) ليتعرف عليها `\copy` مع `NULL 'NULL'`.
- يجب دائماً تحديد أعمدة الاستعلام بالترتيب المطابق لترتيب أعمدة PostgreSQL (وليس `SELECT *`).

### نمط الاستيراد (CSV → PostgreSQL)

**الطريقة المعتمدة:** ملف SQL مؤقت + `psql -f` مع تعطيل المفاتيح الأجنبية.

```powershell
$env:PGPASSWORD = 'كلمة_مرور_postgres'
$env:PGCLIENTENCODING = 'UTF8'

$content = @'
SET session_replication_role = 'replica';
\copy "TableName" ("Col1", "Col2", ...) FROM 'C:\RC\Migration\TableName.csv' WITH (FORMAT CSV, NULL 'NULL', ENCODING 'UTF8');
SET session_replication_role = 'origin';
'@

[System.IO.File]::WriteAllText("C:\RC\Migration\copy_table.sql", $content, [System.Text.Encoding]::ASCII)

& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -h localhost -p 5432 -U postgres -d RubikCare_Dev_V2 -f "C:\RC\Migration\copy_table.sql"
```

**ملاحظات:**
- `SET session_replication_role = 'replica';` يعطّل فحص المفاتيح الأجنبية والمحفزات.
- `ENCODING 'UTF8'` ضروري للبيانات العربية.
- `NULL 'NULL'` يطابق القيمة `NULL` التي كتبها PowerShell.

### نمط ضبط التسلسلات (Sequences)

بعد كل جدول يحتوي على عمود IDENTITY:

```powershell
$content = @'
SELECT setval(pg_get_serial_sequence('"TableName"', 'PrimaryKeyColumn'), (SELECT COALESCE(MAX("PrimaryKeyColumn"), 0) FROM "TableName"), true);
SELECT COUNT(*) FROM "TableName";
'@
[System.IO.File]::WriteAllText("C:\RC\Migration\seq_table.sql", $content, [System.Text.Encoding]::ASCII)
& "C:\Program Files\PostgreSQL\18\bin\psql.exe" -h localhost -p 5432 -U postgres -d RubikCare_Dev_V2 -f "C:\RC\Migration\seq_table.sql"
```

---

## ❌ الأنماط الفاشلة والدروس المستفادة

### 1. `sqlcmd -s ","` لا يصلح للنصوص العربية والفواصل

**الأعراض:** ظهور `?????` بدلاً من النص العربي، أو فشل `\copy` مع `extra data after last expected column`.
**السبب:** `sqlcmd` لا يحيط الحقول بعلامات تنصيص.
**الحل:** PowerShell مع `Export-Csv` / `StreamWriter` (الأنماط أعلاه).

### 2. BOM في بداية CSV

**الأعراض:** `ERROR: invalid input syntax for type integer: "ï»¿1"`.
**السبب:** `sqlcmd -f 65001` يضيف BOM (3 بايتات: `0xEF 0xBB 0xBF`).
**الحل:** `New-Object System.Text.UTF8Encoding($false)` أو حذف البايتات الثلاثة الأولى.

### 3. ترتيب الأعمدة مختلف بين SQL Server و PostgreSQL

**الأعراض:** `invalid input syntax for type timestamp: "email@example.com"` (انزياح الأعمدة).
**السبب:** EF Core قد يعيد ترتيب الأعمدة في PostgreSQL حسب تعريفات `OnModelCreating`.
**الحل:** تحديد قائمة الأعمدة صراحة في `\copy` بترتيب CSV.

### 4. أسماء الجداول والأعمدة بحالة أحرف كبيرة

**الأعراض:** `relation "aspnetusers" does not exist` أو `column "id" does not exist`.
**السبب:** PostgreSQL يحوّل الأسماء غير المحاطة بعلامات تنصيص إلى أحرف صغيرة.
**الحل:** إحاطة أسماء الجداول والأعمدة بعلامات تنصيص مزدوجة `"AspNetUsers"`, `"Id"`، واستخدام ملف SQL مؤقت لتفادي إزالة PowerShell لعلامات التنصيص.

### 5. `GETUTCDATE()` / `GETDATE()` غير موجودة في PostgreSQL

**الأعراض:** `function getutcdate() does not exist`.
**السبب:** دوال خاصة بـ SQL Server.
**الحل:** استبدالها بـ `now()` في `HasDefaultValueSql`.

### 6. `nvarchar` غير موجود في PostgreSQL

**الأعراض:** `type "nvarchar" does not exist`.
**الحل:** حذف `[Column(TypeName = "nvarchar(...)")]` والاعتماد على `[MaxLength]`، أو استبدال `nvarchar` بـ `varchar`/`text`.

### 7. الأقواس المربعة `[...]` في الفهارس وقيود CHECK

**الأعراض:** `syntax error at or near "["`.
**الحل:** استبدال `[Column]` بـ `\"Column\"` (مع الهروب في C#).

### 8. `boolean = 1` غير مدعوم

**الأعراض:** فشل في الفهارس المفلترة.
**الحل:** استبدال `= 1` بـ `= true` و `= 0` بـ `= false`.

### 9. `DateTime Kind=Unspecified` مع `timestamp with time zone`

**الأعراض:** `Cannot write DateTime with Kind=Unspecified to PostgreSQL type 'timestamp with time zone'`.
**الحل:** `AppContext.SetSwitch("Npgsql.EnableLegacyTimestampBehavior", true);` في `Program.cs`.

### 10. Hangfire.SqlServer لا يعمل بدون SqlClient

**الأعراض:** `Please add a NuGet package reference to either 'Microsoft.Data.SqlClient' or 'System.Data.SqlClient'`.
**الحل:** استبدال `Hangfire.SqlServer` بـ `Hangfire.PostgreSql`.

### 11. `MemoryCache` لا يدعم التكرار المباشر

**الأعراض:** `foreach statement cannot operate on variables of type 'MemoryCache'`.
**الحل:** استخدام `mc.Keys` (متاح في .NET 9+).

### 12. `psql` يعرض النتائج في pager ويتوقف

**الأعراض:** توقف الإخراج عند "More".
**الحل:** إضافة `-P pager=off` إلى أمر `psql`.

### 13. `last_value = 1` بعد `setval` خاطئ

**السبب:** استخدام `setval(seq, MAX, true)` يعيد `MAX` كقيمة تالية، بينما `setval(seq, MAX+1, false)` يعيد `MAX+1`. الصحيح: `setval(seq, MAX, true)` تعني أن القيمة التالية هي `MAX + 1`.

### 14. `__EFMigrationsHistory` و `__SeedHistory` و جداول Hangfire

**الملاحظة:** عدد الجداول في PostgreSQL (130) أقل من SQL Server (151) بـ 21 جدولاً. الفرق ليس فقداناً:
- 12 جدولاً لـ Hangfire (SQL Server) — سيتم إنشاؤها في مخطط `hangfire` في PostgreSQL.
- 9 جداول Backup يدوية (`*_Backup_2026*`) — غير موجودة في الكود.
- `__EFMigrationsHistory` و `__SeedHistory` موجودان في PostgreSQL.

---

## ⚠️ ملاحظات توافق متبقية

- **حساسية حالة الأحرف في البحث:** PostgreSQL يفرق بين حالة الأحرف، بينما SQL Server لا يفرق. استعلامات `Contains`/`StartsWith` قد تعيد نتائج مختلفة. الحل: `EF.Functions.ILike`.
- **`BackupService.cs`:** لا يزال يحتوي على `BACKUP DATABASE` و `RESTORE DATABASE` و `xp_dirtree` و `msdb.dbo.backupset` — يحتاج إلى إعادة كتابة لـ PostgreSQL (`pg_dump`/`pg_restore`).
- **`FromSqlRaw` / `ExecuteSqlRaw`:** أي SQL خام يحتوي على بناء جملة SQL Server سيفشل.
- **GUID:** إذا كان هناك عمود `uniqueidentifier` في SQL Server تم نقله كـ `varchar`، فقد يظهر خطأ `operator does not exist: character varying = uuid`.

---

## 📋 ما تبقى (لم يُنجز بعد)

### الجداول المتبقية (~104 جدولاً)

الأولويات المقترحة:

1. **PSP Core:** `PSPPrograms`, `PSPPatients`, `PSPParticipations`, `PSPeRX`, `PSPeRXItems`, `PSPDispensations`, `PSPDispensationItems`, `PSPDispensationPlans`, `PSPDispensationPlanMedications`, `PSPDispensationPlanPhases`, `PSPDispensationPlanPhaseMedications`, `PSPDispensations`, `PSPDispensationTokens`, `PSPDispensationTokenItems`, `PSPRequiredDataEntries`, `PSPPatientDataEntries`, `PSPRequiredTests`, `PSPTestResults`, `PSPFollowUpRecords`, `PSPAdverseEvents`, `PSPReminders`, `PSPInvitations`, `PSPProgramMedications`, `PSPProgramLinks`, `PSPProgramSpecialities`, `PSPPhaseRequiredTests`, `PSPRequiredFollowUps`, `PSPProgramPointSchemes`, `PSPProgramPointRules`, `PSPProgramPointBalances`, `PSPProgramPointTransactions`, `PSPProgramPointRedeemRequests`, `PSPTestResultAttachments`.
2. **المحادثات والإشعارات:** `Conversations`, `Messages`, `MessageAttachments`, `Notifications`, `NotificationTemplates`, `NotificationCampaigns`, `NotificationCampaignRuns`, `NotificationTriggers`, `NotificationTriggerLogs`, `DeviceTokens`, `UserWebPushSubscriptions`, `ClinicMessagingSettings`.
3. **العيادات والوصفات:** `ClinicProgramReferrals`, `ClinicSpecialities`, `ClinicVisits`, `Prescriptions`, `PrescriptionItems`, `DoctorNotes`, `DoctorRatings`.
4. **التجارة والخدمات:** `CommerceCampaigns`, `LedgerTransactions`, `ServiceLedgers`, `ServiceOrders`, `ServiceOrderItems`, `ServicePricingOptions`, `ServiceTargets`, `PharmacySupplyOrders`, `PharmacySupplyOrderItems`, `PharmacyTierProgresses`, `ProductBonuses`, `ProductBonusTiers`, `ProductBundles`, `ProductBundleItems`, `PremiumServices`, `RewardActivities`.
5. **الجداول المرجعية الباقية:** `Countries`, `Cities`, `Areas`, `DiseaseTypes`, `Diseases`, `DrugForms`, `LabTests`, `MedicalServices`, `MedicationCategories`, `MedicationRequests`, `MemberTitles`, `CustomJobTitles`, `SystemJobTitles`, `Specialities`, `ClinicSpecialities`, `ProfessionalLicenses`, `OrganizationTypes`, `OrganizationGroups`, `OrganizationGroupMembers`, `OrganizationInvitations`, `PointSchemeBeneficiaryTypes`, `PharmaCompanyMedicationSpecialities`, `MenuVisibilityRules`, `RubikaValueSettings`, `RubikaWallet`, `RubikaTransactions`, `UserPreferences`, `BackupHistory`, `PSPProgramPoint*` (بقية الجداول المرتبطة).
6. **الجداول التشغيلية:** `CampaignTargetFilters`, `Screens`, `AuditLogs` (إن وُجدت).

### مهام أخرى متبقية

- [ ] **استيراد `__SeedHistory`** من SQL Server إلى PostgreSQL (لتتبع الـ Seedings).
- [ ] **إعادة كتابة `BackupService.cs`** ليعمل مع PostgreSQL (`pg_dump` / `pg_restore`).
- [ ] **فحص `FromSqlRaw` / `ExecuteSqlRaw`** في كل المشروع لتحديد أي SQL خام يحتاج تعديلاً.
- [ ] **اختبار جميع نقاط النهاية (300+ Endpoint)** بعد اكتمال نقل البيانات.
- [ ] **تحديث `appsettings.Production.json`** و `appsettings.json` للسيرفر (بيئة الإنتاج).
- [ ] **إعداد `RubikCare_ProdCopy`** على PostgreSQL (بيئة محاكاة الإنتاج).
- [ ] **إعداد `RubikCare_Production`** على PostgreSQL (بيئة الإنتاج) — بعد التأكد من استقرار الفرع.
- [ ] **تحديث السكريبتات** (`Pre-Migration-Check.ps1`، `Apply-Migrations.ps1`) لتتوافق مع PostgreSQL.
- [ ] **تحديث وثيقة `01-DATABASE-MANAGEMENT.md`** لتعكس الوضع الجديد.
- [ ] **كتابة اختبارات تكامل** للسيناريوهات الحرجة (تسجيل الدخول، PSP، النقاط، الوصفات).

---

## 🗺️ خطة الاستكمال (جلسات متتابعة)

### الجلسة التالية (المقترحة)

1. نقل مجموعة PSP Core بالترتيب:
   - `PSPPrograms` (الجذر)
   - `PSPPatients`
   - `PSPParticipations`
   - `PSPeRX` / `PSPeRXItems`
   - `PSPDispensations` / `PSPDispensationItems`
   - `PSPReminders`
   - `PSPRequiredDataEntries` / `PSPPatientDataEntries`
   - `PSPProgramPointSchemes` / `PSPProgramPointRules` / `PSPProgramPointBalances` / `PSPProgramPointTransactions` / `PSPProgramPointRedeemRequests`
2. اختبار صفحات PSP في التطبيق بعد كل مجموعة.
3. توثيق أي مشاكل جديدة في هذا الملف.

### الجلسات اللاحقة

- نقل مجموعات المحادثات والإشعارات، ثم العيادات والوصفات، ثم التجارة والخدمات، ثم الجداول المرجعية المتبقية.
- فحص التوافق (حساسية حالة الأحرف، `FromSqlRaw`، GUID).
- إعداد بيئات الإنتاج.

---

## 🔗 مراجع ذات صلة

- `01-DATABASE-MANAGEMENT.md` — إدارة قواعد البيانات (SQL Server).
- `01-ARCHITECTURE.md` — الهيكل المعماري.
- `15-DEPLOYMENT.md` — النشر.

---

## 📝 سجل التغييرات

| الإصدار | التاريخ | التغيير |
|---|---|---|
| 1.0 | 2026-12-22 | الإصدار الأولي — توثيق الترحيل حتى 27 جدولاً |
```

---

