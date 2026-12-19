# 00B — PROJECT-BACKLOG (Realigned Edition v9.1)

**الاسم:** PROJECT-BACKLOG — سجل التطوير الحي

**الإصدار:** 9.1 (PWA Pharmacy + Audience Filter + Stage Fixes Edition)
**آخر تحديث:** 19 ديسمبر 2026

**Sprint الحالي:** S10 — Login & Password Recovery Fixes (7 — 15 ديسمبر 2026)
**الحالة:** 🟢 حي — يُحدَّث كل جلسة

**الجمهور:** فريق التطوير + AI Assistants

**الوثائق الشقيقة:** `00C-CHANGELOG.md` (ما تم إنجازه) + `00D-ROADMAP.md` (الجدول الزمني الكلي)

---

## 📖 منهجية هذه الوثيقة (Methodology)

### القاعدة 1: الحالة الحية (Live State Only)
هذه الوثيقة تُجيب على سؤال واحد: **"ما الذي نعمل عليه الآن، وما الذي سيأتي، وما الذي تأجَّل؟"** لا تحتوي على تفاصيل ما تم إنجازه — ذلك في `00C-CHANGELOG.md`.

### القاعدة 2: الوثيقة تطابق الكود (Doc = Code)
أي تعارض بين هذه الوثيقة والكود الفعلي يُحلّ **لصالح الكود**. الوثيقة تُحدَّث لتطابق الواقع، وليس العكس.

### القاعدة 3: كل فجوة موثقة (All Gaps Documented)
كل فجوة بين "ما هو مخطط" و"ما هو منفّذ" تُوثَّق في **§6 Gaps Register** برقم `GAP-NN` وحالة واضحة.

### القاعدة 4: المصدر الوحيد (Single Source of Truth)
- **هنا فقط:** كل ما هو "قيد التنفيذ" أو "متبقٍّ" أو "مؤجل" أو "مُخطط".
- **في `00C` فقط:** كل ما هو "مكتمل" (Done).
- **في `00D` فقط:** الجدول الزمني الكلي (Sprint-by-Sprint) والمعالم.

### القاعدة 5: Sprint = وحدة قابلة للقياس
كل Sprint له: هدف واضح، مخرجات، SP، حالة، تاريخ. لا Sprint بدون هذه العناصر.

**قاعدة ذهبية للـ AI Assistant:**
> عند قراءة هذه الوثيقة، ابدأ من **§3 (Sprint Current)**. لا تقرأ §8 (Sprint History) إلا إذا احتجت حساب Velocity. لا تفترض أن مهمة "مكتملة" لأنها غير موجودة هنا — ابحث عنها في `00C`.

---

## 🎯 الرؤية الحالية (Current Vision — 19 ديسمبر 2026)

RubikCare في مرحلة **Pre-Launch — MVP Completion**. الهدف:

1. **إكمال Notification Hub** (S09 — مكتمل جزئياً) — Hub متطور مستقل يخدم كل وحدات الأعمال.
2. **إصلاح Login & Password Recovery** (S10 — نشط الآن) — إصلاح مشاكل المصادقة والترجمة.
3. **إكمال واجهات Clinic Integration** (S11) — `Join.razor`, `PrescriptionComposer`, `DoctorNotes`, `RequiredDataEntry`.
4. **تحسين Commerce B2B** (S12) — البونص UI، إدارة الحالة، Tiers، Logistics.
5. **إغلاق فجوات PSP Cycle** (S13) — Reports Integration، زر "ابدأ رحلتك".
6. **إكمال Messaging Phase 2** (S14) — Auto-Reply، Attachments، Doctor Rating.
7. **إكمال CMS UI** (S15) — واجهة إدارة المحتوى + جدولة المحتوى.
8. **تفعيل Ledger** (S16) — ربطه بـ `SupplyOrderService` + UI.
9. **الاستعداد لـ Production Launch** (S17).

---

## 🟢 §1: Sprint Plan Overview (v9.1)

### 1.1 Sprint History (ما تم فعلاً)

| Sprint | الاسم | التاريخ | SP Planned | SP Actual | الحالة | Epic |
|---|---|---|---|---|---|---|
| **S01** | Foundation | 16-22 أكتوبر 2026 | 22 | 11 | ✅ مُغلق | E00 |
| **S02** | Points-PSP Integration | 22-23 أكتوبر 2026 | 36 | 46 | ✅ مُغلق | E01 |
| **S03** | MAUI Stabilization | 24-25 أكتوبر 2026 | 27 | 27 | ✅ مُغلق | E01 |
| **S04** | PSP Dispensation | 26-28 أكتوبر 2026 | 53 | 58 | ✅ مُغلق | E01 |
| **S05** | Post-Deploy Fixes 1 | 28-31 أكتوبر 2026 | 24 | 24 | ✅ مُغلق | E01 |
| **S06** | Post-Deploy Fixes 2 | 1-9 نوفمبر 2026 | 34 | 29 | 🟡 مُغلق جزئياً (5 SP → S08) | E01 |
| **S07** | B2B Commerce MVP | 6-11 نوفمبر 2026 | ~50 | ~55 | 🟡 مُغلق جزئياً (تحسينات → S12) | E03 |
| **S08** | PSP Cycle + NH Part 1 | 25-30 نوفمبر 2026 | 103 | 78 | 🟡 مفتوح (25 SP متبقٍ) | E01, E02 |
| **S08.1** | Clinic Flow + Educational Reminders | 27-28 نوفمبر 2026 | ~30 | ~30 | ✅ مُغلق | E04 |
| **S08.2** | CMS Backend (Data Entry + Content Scheduling) | 1-2 ديسمبر 2026 | ~20 | ~20 | ✅ مُغلق (Backend) | E07 |
| **S08.3** | Messaging (Identity Isolation + Tabs) | 3-5 ديسمبر 2026 | ~25 | ~25 | ✅ مُغلق | E05 |
| **S08.4** | B2C Flow (Pharmacy Search + Order) | 18-22 نوفمبر 2026 | ~35 | ~35 | ✅ مُغلق | E03 |
| **S08.5** | PWA Pharmacy Fixes + Barcode Scanner | 14-18 ديسمبر 2026 | ~25 | ~25 | ✅ مُغلق | E01 |
| **S08.6** | Audience Filter Unification (PWA + Mobile) | 14-18 ديسمبر 2026 | ~15 | ~15 | ✅ مُغلق | E01, E04 |
| **S08.7** | Stage Fix + Translation Keys | 18-19 ديسمبر 2026 | ~10 | ~10 | ✅ مُغلق | E06 |
| **S09** | Notification Hub — Phase 2 | 25 نوفمبر — 10 ديسمبر 2026 | 48 | ~40 | 🟡 مفتوح جزئياً | E02 |

### 1.2 Sprint Current (النشط الآن)

| Sprint | الاسم | التاريخ | الحالة | Epic |
|---|---|---|---|---|
| **S10** | **Login & Password Recovery Fixes** | **7 — 15 ديسمبر 2026** | 🟢 **نشط** | E08 |

### 1.3 Sprint Future (المخطط القريب والمتوسط)

| Sprint | الاسم | التاريخ | الحالة | Epic |
|---|---|---|---|---|
| **S10.1** | PWA Cleanup (CSS 404s + Configuration) | 20-22 ديسمبر 2026 | ⏳ مخطط | E01 |
| **S09.1** | Notification Hub — Remaining Fixes | 20-22 ديسمبر 2026 | ⏳ مخطط | E02 |
| **S11** | Clinic Integration — UI Completion | 16-25 ديسمبر 2026 | ⏳ مخطط | E04 |
| **S12** | Commerce Enhancements | 26 ديسمبر 2026 — 5 يناير 2027 | ⏳ مخطط | E03 |
| **S13** | PSP Cycle — Final Polish | 6-15 يناير 2027 | ⏳ مخطط | E01 |
| **S14** | Messaging Phase 2 | 16-25 يناير 2027 | ⏳ مخطط | E05 |
| **S15** | CMS UI | 26 يناير — 5 فبراير 2027 | ⏳ مخطط | E07 |
| **S16** | Ledger Activation | 6-15 فبراير 2027 | ⏳ مخطط | E03 |
| **S17** | Production Launch Prep | 16-28 فبراير 2027 | ⏳ مخطط | E06 |

### 1.4 Epic Map

| Epic | الاسم | Sprint(s) | الحالة |
|---|---|---|---|
| **E00** | Foundation | S01 | ✅ |
| **E01** | PSP Cycle | S02, S03, S04, S05, S06, S08, S08.5, S08.6, S10.1, S13 | 🟡 (S08, S10.1, S13 متبقيان) |
| **E02** | Notification Hub | S08 (Part 1), S09 (Part 2), S09.1 | 🟡 (S09, S09.1 مفتوحان) |
| **E03** | Commerce B2B + B2C | S07, S08.4, S12, S16 | 🟡 (S12, S16 متبقيان) |
| **E04** | Clinic Integration | S08.1, S08.6, S11 | 🟡 (S11 متبقي) |
| **E05** | Messaging | S08.3, S14 | 🟡 (S14 متبقي) |
| **E06** | Production Launch | S08.7, S17 | 🟡 (S17 متبقي) |
| **E07** | CMS | S08.2, S15 | 🟡 (S15 متبقي) |
| **E08** | Auth & Localization Fixes | S10 | 🟢 (نشط) |

---

## 🟢 §2: Sprint History — التفاصيل الموجزة

> **ملاحظة:** التفاصيل الكاملة لكل مهمة مكتملة موجودة في `00C-CHANGELOG.md`. هنا ملخص فقط.

### S01 — Foundation (16-22 أكتوبر 2026) — ✅ مُغلق
- **الهدف:** بناء الأساس (Identity, Menus, Translation, Caching).
- **SP:** 22 مخطط / 11 فعلي.
- **المتبقي:** 11 SP (مؤجلة إلى ما بعد MVP — غير حرجة).

### S02 — Points-PSP Integration (22-23 أكتوبر 2026) — ✅ مُغلق
- **الهدف:** ربط نظام النقاط بـ PSP.
- **SP:** 36 مخطط / 46 فعلي.
- **المتبقي:** 11 SP (P5.1-P5.3 → S13).

### S03 — MAUI Stabilization (24-25 أكتوبر 2026) — ✅ مُغلق
- **الهدف:** استقرار تطبيق MAUI.
- **SP:** 27 مخطط / 27 فعلي.

### S04 — PSP Dispensation (26-28 أكتوبر 2026) — ✅ مُغلق
- **الهدف:** دورة الصرف الكاملة.
- **SP:** 53 مخطط / 58 فعلي.

### S05 — Post-Deploy Fixes 1 (28-31 أكتوبر 2026) — ✅ مُغلق
- **الهدف:** إصلاحات ما بعد النشر.
- **SP:** 24 مخطط / 24 فعلي.

### S06 — Post-Deploy Fixes 2 (1-9 نوفمبر 2026) — 🟡 مُغلق جزئياً
- **الهدف:** إصلاحات إضافية.
- **SP:** 34 مخطط / 29 فعلي.
- **المتبقي:** 5 SP (S3.6-H3/H4/H5 → S08).

### S07 — B2B Commerce MVP (6-11 نوفمبر 2026) — 🟡 مُغلق جزئياً
- **الهدف:** B2B Commerce MVP (Backend + UI).
- **SP:** ~50 مخطط / ~55 فعلي.
- **المتبقي:** تحسينات (البونص UI، إدارة الحالة) → S12.
- **إضافات S08.5 (14-18 ديسمبر 2026):**
  - ✅ فحص 7 صفحات Company Side: `CommerceLanding`, `CompanyCommerceWrapper`, `CompanyOrderDetails`, `CompanySettingsWrapper`, `CompanyCampaigns`, `CompanyBundles`, `MedicationDetail`.
  - ✅ فحص `SupplyOrdersController` (11 endpoint مطابق للوثيقة).
  - ✅ إصلاح `OrderDetailsPage` (البونص + `ApiResponse` wrapper — `GetAsync<SupplyOrderDetail>` بدل `GetAsync<ApiResponse<SupplyOrderDetail>>`).
  - ✅ إضافة `BonusQuantity` لـ `OrderItem` class + UI (badge أخضر).

### S08 — PSP Cycle + NH Part 1 (25-30 نوفمبر 2026) — 🟡 مفتوح
- **الهدف:** إغلاق فجوات PSP Cycle + Notification Hub (المرحلة الأولى).
- **SP:** 103 مخطط / 78 فعلي.
- **المتبقي:** 25 SP (S6-P1-3, P2, P3, BLOCK-1 → S13؛ NH-1→NH-20 → S09).

### S08.1 — Clinic Flow + Educational Reminders (27-28 نوفمبر 2026) — ✅ مُغلق
- **الهدف:** إكمال تدفق زيارة العيادة عبر QR، إصلاح مشاكل MAUI (الصفحة البيضاء، 401)، إضافة عداد الزيارات، وتأسيس محرك التذكيرات التعليمية.
- **SP:** ~30 مخطط / ~30 فعلي.
- **المخرجات الرئيسية:**
  - إصلاح `ClinicVisitConfirmPage` (الصفحة البيضاء).
  - إصلاح 401 في `ConfirmVisit` (استخدام `userProfileId`).
  - تطبيق قاعدة 7 أيام بين الزيارات.
  - إضافة `VisitsCount` لكارت المريض.
  - إنشاء `PatientRequiredDataEntryView.razor`.
  - تأسيس `PSPProgramLink` Scheduling Fields + `AnchorDataEntryID`.
  - إنشاء `EducationalReminderJob` (Hangfire).
  - تحديث `SubmitRequiredDataHandler` لتوليد التذكيرات.

### S08.2 — CMS Backend (1-2 ديسمبر 2026) — ✅ مُغلق (Backend)
- **الهدف:** إكمال Backend نظام CMS (Data Entry + Content Scheduling + Multi-Medication Dispensing).
- **SP:** ~20 مخطط / ~20 فعلي.
- **المخرجات الرئيسية:**
  - ✅ Data Entry Forms (Backend) — تعريف الحقول من الشركة + إدخال القيم من المريض.
  - ✅ Content Scheduling (Backend) — `PSPProgramLinks` مع `IsScheduled` + `TriggerType` + `AnchorDataEntryID` + `StartAfterDays` + `FrequencyDays`.
  - ✅ `GenerateRemindersForScheduledContentAsync` في `SubmitRequiredDataHandler`.
  - ✅ Multi-Medication Dispensing (Backend) — `PSPeRXItem` + `PSPDispensation`.
- **المتبقي (→ S15):**
  - Content Filtering in `PspDetailComponent` (عرض المحتوى حسب `ReminderDate`).
  - CMS UI (واجهة إدارة المحتوى).
  - `PSPDispensation` لكل `PSPeRXItem` (مش واحد لكل `PSPeRX`).
  - ربط `PSPProgramLink` بـ `PSPReminder` (عبر `ReferenceID`).

### S08.3 — Messaging (3-5 ديسمبر 2026) — ✅ مُغلق
- **الهدف:** إصلاح Messaging — فصل الهوية الشخصية عن المهنية + Tabs.
- **SP:** ~25 مخطط / ~25 فعلي.
- **المخرجات الرئيسية:**
  - ✅ Conversations + Messages (Backend + Frontend).
  - ✅ Identity Isolation (`CurrentUserRole` + `SenderOrganizationID`).
  - ✅ Tabs (Personal/Professional) في `ConversationsListPage`.
  - ✅ إشعارات (بدون إشعار المرسل — `senderProfileId` مستبعد).
  - ✅ إخفاء تبويب "مهني" للمستخدم العادي (`_hasOrganizations`).
- **المتبقي (→ S14):**
  - Auto-Reply (`AutoReplyMessage`).
  - Messaging Policy (`PSP_ONLY` / `REGISTERED_ONLY`).
  - Conversation Duration (`ConversationDurationDays`).
  - Attachments (`MessageAttachments` — كيان موجود، لا Endpoint).
  - Doctor Rating (`DoctorRating` — كيان موجود، لا UI).
  - B2B (Rep ↔ Pharmacy).

### S08.4 — B2C Flow (18-22 نوفمبر 2026) — ✅ مُغلق
- **الهدف:** إكمال B2C Flow (Pharmacy Search + Order + Tracking).
- **SP:** ~35 مخطط / ~35 فعلي.
- **المخرجات الرئيسية:**
  - ✅ Pharmacy Search (Search + Filter + Card + Grid).
  - ✅ Pharmacy Detail (PSP + Regular Tabs).
  - ✅ Medication Request (Search + Cart + Confirm + Submit).
  - ✅ Patient My Orders.
  - ✅ Order Tracker.
  - ✅ `OrganizationsController` + `PatientOrdersController` + `PharmacyController`.
  - ✅ Notifications (FCM + Web Push + DB).
  - ✅ MAUI Bridge Pattern (`EventCallback` + `Parameters`).

### S08.5 — PWA Pharmacy Fixes + Barcode Scanner (14-18 ديسمبر 2026) — ✅ مُغلق
- **الهدف:** إصلاح PWA Pharmacy Side — Reports في NavMenu + Barcode Scanner + Validation + Endpoint الصحيح.
- **SP:** ~25 مخطط / ~25 فعلي.
- **المخرجات الرئيسية:**
  - ✅ حذف كارت التقارير من `PharmacyDashboard` (في Shared.UI) — ونقله لـ `NavMenu` (في PWA).
  - ✅ تعديل CSS الـ 3 بوكسات في Hero (grid 3 columns).
  - ✅ إضافة "التقارير والإحصائيات" في `NavMenu.razor` — بس لما `IsCurrentOrganizationPharmacy` (TypeId=3).
  - ✅ إضافة `IsCurrentOrganizationPharmacy` + `NavigateToPharmacyReportsCommand` في `AppShellViewModel` (Mobile).
  - ✅ إضافة `<script src="https://unpkg.com/html5-qrcode@2.3.8/html5-qrcode.min.js">` في `index.html`.
  - ✅ إضافة `<script src="_content/RubikCare.Shared.UI/js/barcodeScanner.js">` في `index.html`.
  - ✅ إصلاح `barcodeScanner.js` — إضافة `_isStopping` flag + حماية `clear()` + `if (this._dotNetRef)`.
  - ✅ إصلاح `BarcodeScanner.razor.css` — تخفيف الـ Overlay (كان `rgba(0,0,0,0.85)` → `transparent` + spinner خفيف + نص بخلفية خفيفة).
  - ✅ إصلاح `pharmacyscantokenpage.css` — تحسين ألوان `pst-info-label` و `pst-item-meta` (من `#7A9BB0` → `#546E7A`).
  - ✅ إصلاح **Validation** — مقارنة `response.ProgramId` بالـ `ProgramId` المعروض.
  - ✅ إصلاح **DispenseNow** — الـ Endpoint الصح `api/Dispense/confirm` (مش `confirm-dispense`).
  - ✅ إصلاح **PharmacistId** — من `AuthenticationStateProvider` (Claims `UserProfileId`) — بدل `CurrentUserProfileState` (اللي مش بيتحط).
  - ✅ إضافة `GetDisplayFileName` لعرض اسم الملف بدل URL كامل في `PspHistoryTab` + `ProgramDetailsComponent`.
  - ✅ إضافة 6 مفاتيح ترجمة في جدول `Resources`:
    - `SHARED.PHARMACY_SCAN.ITEMS_TITLE` → "الأدوية المطلوبة" / "Required Items"
    - `SHARED.PHARMACY_SCAN.QUANTITY` → "الكمية" / "Quantity"
    - `SHARED.PHARMACY_SCAN.UNIT_PRICE` → "سعر الوحدة" / "Unit Price"
    - `SHARED.PHARMACY_SCAN.POINTS_DISCOUNT` → "خصم النقاط" / "Points Discount"
    - `SHARED.PHARMACY_SCAN.DISPENSE_SELECTED` → "صرف المحدد" / "Dispense Selected"
    - `SHARED.PHARMACY_SCAN.WRONG_PROGRAM` → "الرمز لا يخص البرنامج المفتوح" / "Token does not belong to the opened program"
- **ملاحظات:**
  - `barcodeScanner.js` — رسالة `Stop already in progress — skipping` — **مش مشكلة** (بيتخطى الـ stop المكرر).
  - TS7006/TS2339 في `index.html` — من `window.saveFileFromBase64` — **مش مؤثر** على التشغيل (GAP-25).

### S08.6 — Audience Filter Unification (PWA + Mobile) (14-18 ديسمبر 2026) — ✅ مُغلق
- **الهدف:** توحيد Audience Filter (Patient=1, Pharmacist=2, Doctor=3) في PWA + Mobile.
- **SP:** ~15 مخطط / ~15 فعلي.
- **المخرجات الرئيسية:**
  - ✅ إضافة `CurrentUserAudience` + `GetVisibleLinks` + `OverrideAudience` في `ProgramDetailsComponent` + `ProgramDetailsWrapper`.
  - ✅ إضافة `OverrideAudience` في `ProgramDetailsWrapper` (Shared.UI).
  - ✅ إضافة `GetCurrentAudience()` + `SetAudienceAsync()` + شرط `if (!OverrideAudience.HasValue)` في `LoadProgram`.
  - ✅ تمرير `Audience` عبر Query String في PWA: `?audience=2` (صيدلي) / `?audience=3` (دكتور).
  - ✅ تعديل `PharmacyGateway` (PWA) + `PspGateway` (PWA) + `ProgramDetailsPage` (PWA) + `PspSearchPage` (PWA).
  - ✅ تعديل `ProgramDetailsPage.xaml.cs` (Mobile) — تأجيل `LoadBlazorComponent` لـ `ApplyQueryAttributes` عشان `Audience` يكون متاح قبل أول رندر.
  - ✅ تعديل `PharmacyGatewayFlow` + `PspGatewayFlow` (Mobile) — إضافة `Audience=2/3` في parameters.
  - ✅ تعديل `MyPharmacyViewModel` + `MyPharmacyPage` + `ClinicDashboardPage` + `PspSearchPage` + `PspSearchViewModel` + `PointsDashboardPage` + `RepDashboardPage` (Mobile).

### S08.7 — Stage Fix + Translation Keys (18-19 ديسمبر 2026) — ✅ مُغلق
- **الهدف:** إصلاح `test.rubikcare.com` + إضافة مفاتيح ترجمة ناقصة.
- **SP:** ~10 مخطط / ~10 فعلي.
- **المخرجات الرئيسية:**
  - ✅ إصلاح `test.rubikcare.com` — تشغيله على `RubikCare_Dev_V2` + Redirect لـ `stagepu.rubikcare.com`:
    - إضافة `appsettings.Test.json` في `C:\WebSite\RubikCareNew` (بدون ConnectionStrings).
    - تعديل `web.config` — `ASPNETCORE_ENVIRONMENT = Test`.
    - إعادة تشغيل الـ Site في IIS.
  - ✅ **ملاحظة:** `appsettings.Secrets.json` (فيه `ConnectionStrings: RubikCare_Dev_V2`) **لازم يبقى موجود** في `RubikCareNew` — لأن `Test.json` مش فيه ConnectionStrings — و `Program.cs` ترتيب التحميل: `appsettings.json` → `Secrets.json` → `appsettings.{Environment}.json` → `Test.json` بيكسب على `Secrets` — بس `Test.json` مفيهوش ConnectionStrings — فـ `Secrets` هو اللي بيحدد DB.
  - ✅ إضافة 6 مفاتيح ترجمة `SHARED.PHARMACY_SCAN.*` (تفاصيل في S08.5).

### S09 — Notification Hub — Phase 2 (25 نوفمبر — 10 ديسمبر 2026) — 🟡 مفتوح جزئياً
- **الهدف:** بناء Notification Hub متطور مستقل يخدم كل وحدات الأعمال.
- **SP:** 48 مخطط / ~40 فعلي.
- **المكتمل:**
  - ✅ Core (Entities + Migrations).
  - ✅ Services (CampaignExecutionService + TargetResolverService + TemplateRendererService + ScheduleCalculator).
  - ✅ API (7 Controllers).
  - ✅ UI (NotificationHub + CampaignWizard + TriggerWizard).
  - ✅ إزالة CronExpression + Migration `20261204131928_ReplaceCronWithRecurrenceFields`.
  - ✅ إصلاح TargetResolverService (branches لكل TargetType).
  - ✅ إصلاح Activate (ScheduleCalculator بدل UtcNow.AddMinutes(1)).
  - ✅ إصلاح Delete (حذف Notifications + Runs + Filters قبل Campaign).
  - ✅ تصحيح `CampaignStatus` (Draft=1, Active=2, Paused=3, Completed=4).
  - ✅ تصحيح `CampaignTargetType` (ALL=99، أسماء CAPS).
- **المتبقي (→ S09.1):**
  - ⏳ `ScheduleTime = NULL` — `CampaignWizardComponent.razor` (parts.Length >= 2 + int.TryParse).
  - ⏳ `PreviewAudience` 404 — `NotificationHubClientService` (GET بدل POST).
  - ⏳ Testing شامل (FCM + Web Push + In-App + Triggers).
  - ⏳ `ClinicControllerTests.cs` Build Error (CS0246) — مش في النطاق.

---

## 🟢 §3: Sprint Current — S10 (Login & Password Recovery Fixes)

### 3.1 الهدف

إصلاح مشاكل المصادقة (Login) واستعادة كلمة المرور (Forgot Password) في تطبيق الويب، مع إصلاح الترجمة في الصفحات دي (بايظة).

### 3.2 المهام (S10)

| # | المهمة | SP | الحالة | المرجع |
|---|---|---|---|---|
| **S10-P1-01** | إصلاح Login في الويب (مشاكل تسجيل الدخول) | 5 | ⏳ | — |
| **S10-P1-02** | إصلاح Forgot Password (استعادة كلمة المرور) | 5 | ⏳ | — |
| **S10-P1-03** | إصلاح الترجمة في صفحات Login/Register/Forgot Password | 3 | ⏳ | — |
| **S10-P2-01** | اختبار E2E لـ Login + Forgot Password | 3 | ⏳ | — |
| **S10-P2-02** | التحقق من الترجمة (كل المفاتيح موجودة) | 2 | ⏳ | — |
| **المجموع** | | **18** | | |

### 3.3 المخرجات المتوقعة (Deliverables)

- [ ] Login يعمل بدون أخطاء (Web).
- [ ] Forgot Password يعمل (إرسال إيميل + إعادة تعيين).
- [ ] الترجمة في الصفحات دي صحيحة (عربي + إنجليزي).
- [ ] اختبار E2E كامل.
- [ ] لا يوجد 404 أو 500 في الصفحات دي.

### 3.4 الاعتمادات (Dependencies)

- `02-identity-Authentication.md` — الهوية والمصادقة.
- `04-TRANSLATION.md` — الترجمة.
- `06-troubleshooting-methodology.md` — منهجية حل المشاكل.

---

## 🟠 §4: Sprint Future — S11 (Clinic Integration — UI Completion)

### 4.1 الهدف

إكمال الواجهات الناقصة لـ Clinic Integration (`Join.razor`, `PrescriptionComposer`, `DoctorNotes`, `RequiredDataEntry`).

### 4.2 المهام (S11)

| # | المهمة | SP | الحالة | GAP |
|---|---|---|---|---|
| **S11-P1-01** | تعديل `Join.razor` لدعم كود الإحالة + استدعاء `enroll` | 5 | ❌ 0% | GAP-02 |
| **S11-P1-02** | إنشاء `PrescriptionComposerView.razor` | 8 | ❌ 0% | GAP-12, GAP-14 |
| **S11-P1-03** | ربط `PrescriptionComposerView` بـ `PrescriptionController` | 3 | ❌ 0% | GAP-12 |
| **S11-P2-01** | إنشاء `DoctorNotesView.razor` + `DoctorNoteController` | 5 | ❌ 0% | GAP-03 |
| **S11-P2-02** | إنشاء `PSPDataEntryResult` + `PatientRequiredDataEntryPage` | 8 | 🟡 (جزئي — `PatientRequiredDataEntryView` موجود) | GAP-13, GAP-15 |
| **S11-P3-01** | مفاتيح الترجمة (`CLINIC_REFERRAL.*`) | 2 | ❌ 0% | — |
| **S11-P3-02** | اختبار E2E (Clinic Referral + Prescription) | 5 | ❌ 0% | — |
| **المجموع** | | **36** | | |

### 4.3 الاعتمادات

- `ClinicReferralController` (4 Endpoints) — ✅ موجود.
- `PrescriptionController` (8 Endpoints) — ✅ موجود.
- `[#29]` (ملخص جلسة تطوير الوصفات).

---

## 🟠 §5: Sprint Future — S12–S17

### S12 — Commerce Enhancements (26 ديسمبر 2026 — 5 يناير 2027)

| # | المهمة | SP | GAP |
|---|---|---|---|
| S12-P1-01 | إصلاح نظام البونص في الواجهة | 5 | GAP-04 |
| S12-P1-02 | إصلاح إدارة حالة الطلب من الشركة | 5 | GAP-05 |
| S12-P2-01 | Campaigns Auto-Apply في `SupplyOrderService` | 3 | GAP-06 |
| S12-P2-02 | Tiers Page (UI + API) | 5 | GAP-07 |
| S12-P2-03 | Logistics Page (UI + API) | 5 | GAP-08 |
| S12-P3-01 | CompanyStockController (4 Endpoints) | 3 | GAP-09 |
| S12-P3-02 | CompanyAgreementsController (6 Endpoints) | 3 | GAP-10 |
| **المجموع** | | **29** | |

### S13 — PSP Cycle — Final Polish (6-15 يناير 2027)

| # | المهمة | SP |
|---|---|---|
| S13-P1-01 | S3.6-H5: تعديل زر "ابدأ رحلتك" | 3 |
| S13-P1-02 | S6-P2-1: `GetAdherenceHandler` — إضافة Points | 2 |
| S13-P1-03 | S6-P2-2: `GetPharmacyFinancialHandler` — فصل PointsDiscount | 3 |
| S13-P1-04 | S6-P2-3: `GetProgramLifecycleHandler` — إضافة Points | 2 |
| S13-P2-01 | S6-P3-1: تظبيط تاريخ الأوردر في "طلباتي" | 2 |
| S13-P2-02 | S6-P3-2: صفحة "دعواتي" من عند الدكتور | 3 |
| S13-P2-03 | BLOCK-1: حل 403 في `patient-details` | 2 |
| **المجموع** | | **17** | |

### S14 — Messaging Phase 2 (16-25 يناير 2027)

| # | المهمة | SP | GAP |
|---|---|---|---|
| S14-P1-01 | تفعيل الرد التلقائي (AutoReplyMessage) | 5 | — |
| S14-P1-02 | تفعيل سياسة المراسلة (PSP_ONLY / REGISTERED_ONLY) | 5 | — |
| S14-P1-03 | تفعيل مدة المحادثة (ConversationDurationDays) | 3 | — |
| S14-P2-01 | إضافة Endpoint للمرفقات | 5 | — |
| S14-P2-02 | إضافة UI للتقييم (DoctorRating) | 5 | — |
| S14-P2-03 | دعم B2B (Rep ↔ Pharmacy) | 5 | — |
| **المجموع** | | **28** | |

### S15 — CMS UI (26 يناير — 5 فبراير 2027)

| # | المهمة | SP |
|---|---|---|
| S15-P1-01 | إضافة تصفية المحتوى حسب ReminderDate في `PspDetailComponent` | 5 |
| S15-P1-02 | إنشاء واجهة CMS في الويب (رفع المحتوى + الجدولة) | 8 |
| S15-P2-01 | إنشاء PSPDispensation لكل PSPeRXItem | 5 |
| S15-P2-02 | ربط PSPProgramLink بـ PSPReminder (عبر ReferenceID) | 3 |
| S15-P2-03 | دعم وحدات أعمال أخرى في CMS | 5 |
| **المجموع** | | **26** | |

### S16 — Ledger Activation (6-15 فبراير 2027)

| # | المهمة | SP | GAP |
|---|---|---|---|
| S16-P1-01 | ربط `LedgerService` بـ `SupplyOrderService` (Confirm/Deliver/Cancel) | 5 | GAP-01 |
| S16-P1-02 | Ledger UI (Pharmacy + Company) | 8 | GAP-01 |
| S16-P2-01 | اختبار E2E للـ Ledger | 3 | GAP-01 |
| **المجموع** | | **16** | |

### S17 — Production Launch Prep (16-28 فبراير 2027)

| # | المهمة | SP |
|---|---|---|
| S17-P1-01 | Security Audit | 8 |
| S17-P1-02 | Performance Optimization | 8 |
| S17-P1-03 | Load Testing (1000+ users) | 5 |
| S17-P2-01 | Documentation + User Manuals | 5 |
| S17-P2-02 | Training Material | 3 |
| **المجموع** | | **29** | |

### S10.1 — PWA Cleanup (CSS 404s + Configuration) (20-22 ديسمبر 2026)

| # | المهمة | SP | GAP |
|---|---|---|---|
| S10.1-P1-01 | إصلاح CSS 404s — إضافة `<link>` في `index.html` (4 ملفات) | 3 | GAP-23 |
| S10.1-P1-02 | ضبط `pwa + Api` Configuration — Multiple startup projects | 2 | GAP-24 |
| S10.1-P2-01 | التحقق من Build + تشغيل API + PWA من Terminalين | 2 | — |
| **المجموع** | | **7** | |

### S09.1 — Notification Hub — Remaining Fixes (20-22 ديسمبر 2026)

| # | المهمة | SP | GAP |
|---|---|---|---|
| S09.1-P1-01 | `ScheduleTime = NULL` — `CampaignWizardComponent.razor` | 3 | GAP-21 |
| S09.1-P1-02 | `PreviewAudience` 404 — `NotificationHubClientService` | 2 | GAP-22 |
| S09.1-P2-01 | Testing شامل (FCM + Web Push + In-App + Triggers) | 3 | — |
| **المجموع** | | **8** | |

---

## 🔴 §6: Gaps Register (الفجوات الموثقة)

| # | الفجوة | الحالة | Sprint | الأولوية | المرجع |
|---|---|---|---|---|---|
| **GAP-01** | `Ledger` غير مفعّل في الواجهة | 🟡 موجود، غير مفعّل | S16 | 🟠 | `23-COMMERCE-ENGINE §0.6` |
| **GAP-02** | `Join.razor` لا يكمل الاشتراك | ❌ 0% | S11 | 🔴 | `[#29]` |
| **GAP-03** | `DoctorNoteController` غير موجود | ❌ | S11 | 🟠 | `[#29]` |
| **GAP-04** | نظام البونص — إصلاحات UI | 🟡 جزئي — `BonusQuantity` + badge أخضر + إصلاح `OrderDetailsPage` (S08.5) | S12 (المتبقي) | 🟠 | `23-COMMERCE-ENGINE §13` |
| **GAP-05** | إدارة حالة الطلب من الشركة — مراجعة | 🟡 اتفحص — `SupplyOrdersController` (11 endpoint) + `CompanyOrderDetails` (S08.5) | S12 (المتبقي) | 🟠 | `23-COMMERCE-ENGINE §3.1` |
| **GAP-06** | Campaigns Auto-Apply غير مطبق | 🟡 CRUD فقط | S12 | 🟡 | `23-COMMERCE-ENGINE §0.6` |
| **GAP-07** | Tiers Page غير موجودة | ❌ | S12 | 🟡 | `23-COMMERCE-ENGINE §6.3` |
| **GAP-08** | Logistics Page غير موجودة | ❌ | S12 | 🟡 | `23-COMMERCE-ENGINE §6.3` |
| **GAP-09** | CompanyStockController غير موجود | ❌ | S12 | 🟡 | `23-COMMERCE-ENGINE §4.8` |
| **GAP-10** | CompanyAgreementsController غير موجود | ❌ | S12 | 🟡 | `23-COMMERCE-ENGINE §4.9` |
| **GAP-11** | Messaging — خلط الرسائل الشخصية/المنظمات | ✅ **اتقفل** (S08.3) | — | — | `09-API-GUIDE §5` |
| **GAP-12** | `PrescriptionComposerView` غير موجود | ❌ 0% | S11 | 🔴 | `[#29]` |
| **GAP-13** | `PSPDataEntryResult` غير موجود | ❌ | S11 | 🟠 | `[#29]` |
| **GAP-14** | `WritePrescriptionPage` غير موجود | ❌ 0% | S11 | 🔴 | `05-PSP §v2` |
| **GAP-15** | `PatientRequiredDataEntryPage` غير موجود | ✅ **موجود** (S08.1, S08.2) | — | — | `05-PSP §v2` |
| **GAP-16** 🆕 | Content Filtering in `PspDetailComponent` (عرض المحتوى حسب `ReminderDate`) | ❌ 0% | S15 | 🔴 | `26-CMS §3.3` |
| **GAP-17** 🆕 | CMS UI (واجهة إدارة المحتوى) | ❌ 0% | S15 | 🟠 | `26-CMS §5.3` |
| **GAP-18** 🆕 | `PSPDispensation` لكل `PSPeRXItem` (مش واحد لكل `PSPeRX`) | 🟡 Backend موجود، UI مفقود | S15 | 🟠 | `26-CMS §4.2` |
| **GAP-19** 🆕 | ربط `PSPProgramLink` بـ `PSPReminder` (عبر `ReferenceID`) | ❌ 0% | S15 | 🟠 | `26-CMS §3.3` |
| **GAP-20** 🆕 | Messaging Phase 2 (Auto-Reply + Attachments + Doctor Rating) | 🟡 Backend جزئي، UI مفقود | S14 | 🟠 | `27-Messaging §7` |
| **GAP-21** 🆕 | `ScheduleTime = NULL` في Campaign Wizard | ❌ | S09.1 | 🔴 | `Notification-Center-v2.1 §13.1` |
| **GAP-22** 🆕 | `PreviewAudience` 404 | ❌ | S09.1 | 🔴 | `Notification-Center-v2.1 §13.1` |
| **GAP-23** 🆕 | CSS 404s في PWA (4 ملفات: `_PSPpresentation.css`, `_pspmassege.css`, `order-tracker.css`, `pharmacy-search.css`) | ❌ | S10.1 | 🟡 | — |
| **GAP-24** 🆕 | `pwa + Api` Configuration (Multiple startup projects — API:5235 + PWA:5127) | ❌ | S10.1 | 🟡 | — |
| **GAP-25** 🆕 | TS7006/TS2339 في `index.html` (`window.saveFileFromBase64`) | 🟢 توثيق — مش مؤثر | S17 (TD) | 🟢 | — |
| **GAP-26** 🆕 | `barcodeScanner.js` — `Stop already in progress — skipping` | 🟢 توثيق — مش مشكلة | — | 🟢 | — |

---

## 📊 §7: Technical Debt Register

### 🔴 Critical Debt

| # | الدين | الموقع | المرجع |
|---|---|---|---|
| **TD-C1** | انتهاك معماري: `@page` في `Shared.UI` | `PharmacyDetailPage.razor` | `01-ARCHITECTURE §2.8` |
| **TD-C2** | خلط Namespaces | `PharmacySearchPage.razor` | `01-ARCHITECTURE §2.8` |
| **TD-C3** | 404 في `/admin/pending-licenses` | `SystemManagment` vs `SystemManagement` | — |
| **TD-C4** | `DispenseController` كله `[AllowAnonymous]` (14 Endpoint) | `Api.Web/Controllers/Pharmacy/` | `09-API-GUIDE §17` |
| **TD-C5** | `Ledger` موجود كـ API لكن غير مفعّل | `23-COMMERCE-ENGINE §0.6` | GAP-01 |

### 🟠 Medium Debt

| # | الدين | الموقع | المرجع |
|---|---|---|---|
| **TD-M1** | زر البحث في `Dashboard` غير مربوط | `Pages/Dashboard.razor` | — |
| **TD-M2** | ازدواجية `FirebaseNotificationService` | `Api.Web` + `Infrastructure` | — |
| **TD-M3** | ازدواجية `IPSPPointSchemeService` | `Application` + `Web` | — |
| **TD-M4** | ازدواجية `MedicineGuideFlow` | `Mobile/Features/PSP/Patient/Views/` | — |
| **TD-M5** | `TD-001`: الطلبات المكررة (Double API Calls) | `Rubikcare.Web` + `Api.Web` | `00C` |
| **TD-M6** | Messaging — خلط الرسائل الشخصية/المنظمات | `MessagingHubPage` | ✅ **اتحل** (S08.3) |

### 🟢 Low Debt

| # | الدين | الموقع |
|---|---|---|
| **TD-L1** | `IMobileNavigationService` (اسم مضلل) | `Shared.UI/Services/` |
| **TD-L2** | `HttpUtility` في Blazor WASM | `PharmacySearch.razor` |
| **TD-L3** | `alert()` بدلاً من Toast | `PspSearch.razor` |
| **TD-L4** | `SystemMenuMenuID` Shadow Property | `MenuAssignments` |
| **TD-L5** | `RoleId` في `MenuVisibilityRule` | بعد Migration |

---

## 📅 §8: Sprint Velocity (آخر 5 Sprints)

| Sprint | Planned | Actual | Ratio | الحالة |
|---|---|---|---|---|
| S04 (PSP Dispensation) | 53 SP | 58 SP | 109% ✅ | مكتمل |
| S05 (Post-Deploy Fixes 1) | 24 SP | 24 SP | 100% ✅ | مكتمل |
| S06 (Post-Deploy Fixes 2) | 34 SP | 29 SP | 85% 🟡 | مكتمل جزئياً |
| S07 (B2B Commerce) | ~50 SP | ~55 SP | 110% ✅ | مكتمل جزئياً |
| S08 (PSP Cycle + NH Part 1) | 103 SP | 78 SP | 76% 🟡 | مفتوح |
| S08.1 (Clinic Flow) | ~30 SP | ~30 SP | 100% ✅ | مكتمل |
| S08.2 (CMS Backend) | ~20 SP | ~20 SP | 100% ✅ | مكتمل (Backend) |
| S08.3 (Messaging) | ~25 SP | ~25 SP | 100% ✅ | مكتمل |
| S08.4 (B2C Flow) | ~35 SP | ~35 SP | 100% ✅ | مكتمل |
| S08.5 (PWA Pharmacy + Barcode) | ~25 SP | ~25 SP | 100% ✅ | مكتمل |
| S08.6 (Audience Filter) | ~15 SP | ~15 SP | 100% ✅ | مكتمل |
| S08.7 (Stage Fix + Translation) | ~10 SP | ~10 SP | 100% ✅ | مكتمل |
| S09 (Notification Hub Part 2) | 48 SP | ~40 SP | 83% 🟡 | مفتوح جزئياً |

**المعدل الفعلي للفريق:** ~45-50 SP/Sprint (بعد استقرار S02–S04 وإنجاز NH Part 1 + S08.1–S08.7).

---

## 🎯 §9: الأولويات الفورية — S10 (Login & Password Recovery Fixes)

### 9.1 الهدف

إصلاح مشاكل المصادقة (Login) واستعادة كلمة المرور (Forgot Password) في تطبيق الويب، مع إصلاح الترجمة في الصفحات دي (بايظة).

### 9.2 المهام (S10)

| # | المهمة | SP | الحالة | المرجع |
|---|---|---|---|---|
| **S10-P1-01** | **إصلاح Login في الويب** — مشاكل تسجيل الدخول (401 / redirect / session) | 5 | ⏳ | `02-identity-Authentication.md` |
| **S10-P1-02** | **إصلاح Forgot Password** — إرسال إيميل + إعادة تعيين كلمة المرور | 5 | ⏳ | `02-identity-Authentication.md` |
| **S10-P1-03** | **إصلاح الترجمة** في صفحات Login/Register/Forgot Password (عربي + إنجليزي) | 3 | ⏳ | `04-TRANSLATION.md` |
| **S10-P2-01** | **اختبار E2E** — Login + Forgot Password (سيناريوهات كاملة) | 3 | ⏳ | — |
| **S10-P2-02** | **التحقق من الترجمة** — كل المفاتيح موجودة في `Resources` table | 2 | ⏳ | `04-TRANSLATION.md` |
| **S10-P2-03** | **إصلاح أي 404/500** في الصفحات دي | 2 | ⏳ | — |
| **المجموع** | | **20** | | |

### 9.3 المخرجات المتوقعة (Deliverables)

- [ ] Login يعمل بدون أخطاء (Web).
- [ ] Forgot Password يعمل (إرسال إيميل + إعادة تعيين).
- [ ] الترجمة في الصفحات دي صحيحة (عربي + إنجليزي).
- [ ] لا يوجد 404 أو 500 في الصفحات دي.
- [ ] اختبار E2E كامل (Login + Forgot Password).

### 9.4 الاعتمادات (Dependencies)

- `02-identity-Authentication.md` — الهوية والمصادقة.
- `04-TRANSLATION.md` — الترجمة.
- `06-troubleshooting-methodology.md` — منهجية حل المشاكل.

### 9.5 الأولويات الفورية (Next 3 Days — 7-9 ديسمبر 2026)

| اليوم | المهمة | المرجع |
|---|---|---|
| **7 ديسمبر** | S10-P1-01: إصلاح Login في الويب | `02-identity-Authentication.md` |
| **8 ديسمبر** | S10-P1-02: إصلاح Forgot Password | `02-identity-Authentication.md` |
| **9 ديسمبر** | S10-P1-03: إصلاح الترجمة في صفحات Login/Register/Forgot Password | `04-TRANSLATION.md` |

**قاعدة صارمة:** لا نبدأ S11 قبل إغلاق S10 (Login & Password Recovery Fixes).

**⚠️ ملاحظة:** S09 (Notification Hub) — لسه مفتوح جزئياً. الأخطاء المتبقية (`ScheduleTime = NULL` + `PreviewAudience` 404) ممكن تتعامل معاها في Sprint فرعي **S09.1** (مقترح — 8 SP) قبل S11.

**⚠️ ملاحظة 2:** S10.1 (PWA Cleanup) — CSS 404s + Configuration — مقترح (7 SP) — ممكن يتنفذ بالتوازي مع S10 أو بعده مباشرة.

---

## 📌 ملخص التقسيم

| الفئة | SP | الحالة |
|-------|-----|--------|
| **P1 — إصلاح Login + Forgot Password + الترجمة** | 13 | ⏳ |
| **P2 — اختبار + التحقق + إصلاح 404/500** | 7 | ⏳ |
| **المجموع** | **20** | |

---
## 🔗 §10: الروابط المرجعية

### الوثائق الشقيقة (يجب قراءتها)

- `00C-CHANGELOG.md` — كل ما تم إنجازه (S01 → S09).
- `00D-ROADMAP.md` — الجدول الزمني الكلي + المعالم.
- `00-MASTER-INDEX.md` — الفهرس الشامل + الحالة الفنية لكل Module.

### الوثائق المرتبطة بالمهام الحالية

- `02-identity-Authentication.md` — مرجع Login & Forgot Password (S10).
- `04-TRANSLATION.md` — مرجع الترجمة (S10).
- `08-NOTIFICATIONS.md` — مرجع Notification Hub (S09.1).
- `05-PSP.md` — مرجع PSP Cycle (S11, S13).
- `06-POINTS.md` — مرجع Points (S13).
- `23-COMMERCE-ENGINE.md` — مرجع Commerce (S12, S16).
- `09-API-GUIDE.md` — مرجع API (كل Sprint).
- `24-pharmacy-B2C-Orders.md` — مرجع B2C (S08.4).
- `26-CMS-DATA-ENTRY.md` — مرجع CMS (S08.2, S15).
- `27-Messaging.md` — مرجع Messaging (S08.3, S14).

### وثائق المعمارية

- `01-ARCHITECTURE.md` — الهيكل المعماري (يُقرأ قبل أي كود).
- `11-PAGE-CREATION.md` — إنشاء الصفحات.
- `04-TRANSLATION.md` — الترجمة.

---

## 📝 §11: سجل تحديثات هذه الوثيقة

| الإصدار | التاريخ | التغييرات |
|---|---|---|
| 6.4 | 5 نوفمبر 2026 | نجاح DashboardFlowPage + OnboardingPage + MedicineGuidePage |
| 7.0 | 11 نوفمبر 2026 | إعادة كتابة كاملة (Live State Edition) |
| 7.2 | 23 نوفمبر 2026 | إضافة §3.3 (Notification Hub — 20 مهمة، 50 SP) + تحديث ملخص Sprint 6 |
| 8.0 | 25 نوفمبر 2026 | إعادة كتابة كاملة (Realigned Edition) وفق Sprint Plan v8.0 (S01–S15) |
| **9.0** | **7 ديسمبر 2026** | **إعادة كتابة كاملة:**<br>✅ إضافة Sprints S08.1 (Clinic Flow) + S08.2 (CMS Backend) + S08.3 (Messaging) + S08.4 (B2C Flow) إلى History<br>🟡 تحديث S09 (Notification Hub) — مفتوح جزئياً (40/48 SP)<br>🆕 إضافة S10 (Login & Password Recovery Fixes) — Sprint Current<br>🆕 إضافة Epic E07 (CMS) + E08 (Auth & Localization Fixes)<br>🔄 إعادة ترقيم Sprints المستقبلية (S11 → S17)<br>✅ إغلاق GAP-11 (Messaging) + GAP-15 (PatientRequiredDataEntryPage)<br>🆕 إضافة GAP-16 → GAP-22 (CMS + Messaging Phase 2 + Notification Hub bugs)<br>✅ إغلاق TD-M6 (Messaging)<br>🔄 تحديث Velocity Chart (S08.1–S09)<br>🔄 تحديث الأولويات الفورية (S10)<br>➕ إضافة قاعدة "S09.1 مقترح" للأخطاء المتبقية |
| **9.1** | **19 ديسمبر 2026** | **تحديث شامل:**<br>✅ إضافة Sprints S08.5 (PWA Pharmacy Fixes + Barcode Scanner) + S08.6 (Audience Filter Unification) + S08.7 (Stage Fix + Translation Keys) إلى History<br>🔄 تحديث S07 (B2B Commerce) — إضافة فحص 7 صفحات + `SupplyOrdersController` + إصلاح `OrderDetailsPage` + `BonusQuantity`<br>🔄 تحديث GAP-04 (جزئي — `BonusQuantity` + badge) + GAP-05 (اتفحص — `SupplyOrdersController`)<br>🆕 إضافة GAP-23 (CSS 404s) + GAP-24 (`pwa + Api` Configuration) + GAP-25 (TS errors) + GAP-26 (`barcodeScanner.js` stop message)<br>🆕 إضافة S10.1 (PWA Cleanup) + S09.1 (Notification Hub Remaining Fixes) في Sprint Future<br>🔄 تحديث Epic Map — إضافة S08.5/S08.6/S08.7 + S10.1 + S09.1<br>🔄 تحديث Velocity Chart — إضافة S08.5/S08.6/S08.7<br>🔄 تحديث الرؤية الحالية + الأولويات الفورية<br>➕ إضافة ملاحظة S10.1 (PWA Cleanup) في §9.5 |

---

## 📋 قواعد المشروع الذهبية (Golden Rules)

- ❌ لا تعدل Migration قديم — Migration جديد فقط.
- ✅ استخدم `IGenericService<T>` بدل `DbContext` مباشرة.
- ✅ `N''` prefix للعربية في SQL.
- ✅ `MERGE` بدل `INSERT/UPDATE`.
- ✅ استخدم `T("KEY")` للترجمة.
- ❌ لا `Set-Content` لملفات `.razor`/`.cshtml` (تتلف العربية).
- ✅ كل رد يبدأ بـ `[#رقم]` (ترقيم تصاعدي).
- ✅ خطوة واحدة لكل رد.
- ✅ مناقشة قبل التنفيذ.
- ✅ **الوثيقة تطابق الكود** (القاعدة 2).
- ✅ **كل فجوة موثقة** (القاعدة 3).

---

## ⚠️ ملاحظات مهمة على v9.1

### 1️⃣ S09 (Notification Hub) — مفتوح جزئياً
- **المكتمل:** Core + Services + API + UI + إزالة CronExpression + إصلاحات
- **المتبقي:** `ScheduleTime = NULL` + `PreviewAudience` 404 + Testing
- **مقترح:** Sprint فرعي **S09.1** (8 SP) قبل S11

### 2️⃣ Sprints جديدة من الجلسة السابقة
- **S08.5 (PWA Pharmacy + Barcode):** ~25 SP — Reports في NavMenu + Barcode Scanner + Validation + `confirm` endpoint + 6 مفاتيح ترجمة
- **S08.6 (Audience Filter):** ~15 SP — توحيد (Patient=1, Pharmacist=2, Doctor=3) في PWA + Mobile
- **S08.7 (Stage Fix):** ~10 SP — `test.rubikcare.com` + `appsettings.Test.json` + `web.config`

### 3️⃣ Gaps اللي اتقفلت
- **GAP-11:** Messaging — خلط الرسائل ✅ (S08.3)
- **GAP-15:** `PatientRequiredDataEntryPage` ✅ (S08.1, S08.2)

### 4️⃣ Gaps جديدة (من الجلسة السابقة)
- **GAP-23:** CSS 404s في PWA (4 ملفات) → S10.1
- **GAP-24:** `pwa + Api` Configuration → S10.1
- **GAP-25:** TS7006/TS2339 في `index.html` → S17 (TD)
- **GAP-26:** `barcodeScanner.js` — `Stop already in progress` (توثيق — مش مشكلة)

### 5️⃣ Gaps جديدة (من الملفات — v9.0)
- **GAP-16 → GAP-19:** CMS (Content Filtering + UI + Multi-Medication + ربط Reminder)
- **GAP-20:** Messaging Phase 2
- **GAP-21, GAP-22:** Notification Hub bugs

### 6️⃣ Epic E07 (CMS) + E08 (Auth)
- **E07 (CMS):** S08.2 (Backend) + S15 (UI)
- **E08 (Auth):** S10 (Login & Password Recovery)

### 7️⃣ Sprints فرعية مقترحة
- **S09.1 (Notification Hub Remaining):** 8 SP — `ScheduleTime = NULL` + `PreviewAudience` 404 + Testing
- **S10.1 (PWA Cleanup):** 7 SP — CSS 404s + Configuration

---

**نهاية 00B — PROJECT-BACKLOG (v9.1) — 19 ديسمبر 2026**
```

---
