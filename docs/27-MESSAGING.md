# 27 — Messaging (نظام المراسلات والتبويبات الشخصية/المهنية)

الإصدار: 1.0 (Draft) آخر تحديث: 5 ديسمبر 2026  
الحالة: 🟡 مسودة — تُراجع بعد التنفيذ الكامل  
الجمهور: فريق التطوير + AI Assistants  
المرجع الإلزامي: يُقرأ قبل أي تطوير يتعلق بالمحادثات، الإشعارات، أو التبويبات.

---

## 📌 الجزء صفر: الفلسفة والرؤية

### 0.1 الرؤية العامة

"نظام المراسلات في RubikCare يربط المرضى بالعيادات والصيدليات وشركات الأدوية،
مع الفصل التام بين **الهوية الشخصية** (المريض كفرد) و**الهوية المهنية** (عضو منظمة
يرد باسمها). لا يجوز أن تتسرب رسالة شخصية إلى زملاء العمل، ولا أن ينتحل مستخدم
صفة منظمة دون علمها."

**الترجمة التقنية:**

- **Conversation**: كيان واحد لكل علاقة (مريض ↔ منظمة) — مع حقل `SenderOrganizationID`
  لتحديد ما إذا كانت المحادثة أُرسلت باسم منظمة أم لا.
- **Message**: رسالة فردية داخل المحادثة، مع `SenderProfileID` (دائمًا) و
  `SenderOrganizationID` (اختياري — على مستوى المحادثة).
- **Identity Isolation**: الفصل بين `CurrentUserRole = "PATIENT"` و
  `CurrentUserRole = "CLINIC_STAFF"` يتم عبر تمرير `currentUserId` إلى
  `MapToResponseDto`.
- **Tabs**: واجهة المستخدم تفصل بين "شخصي" (محادثاتي كمريض) و"مهني"
  (محادثات المنظمة التي أنتمي إليها).

### 0.2 المبدأ الأساسي

"كل رسالة لها سياقان: من أرسلها (UserProfileID)، وباسم من أُرسلت
(SenderOrganizationID). لا يجوز الخلط بينهما."

---

## 🎯 الجزء الأول: نظرة عامة تقنية

| المكون | الوصف | الحالة |
|--------|-------|--------|
| Conversations | محادثات بين مريض ومنظمة (مع `SenderOrganizationID` للتمييز) | ✅ Backend + Frontend |
| Messages | رسائل داخل المحادثة (مع `SenderProfileID` + `MessageType`) | ✅ Backend + Frontend |
| Identity Isolation | `CurrentUserRole` (PATIENT / CLINIC_STAFF) + `DisplayName` صحيح | ✅ (بعد إصلاح `MapToResponseDto`) |
| Tabs (Personal/Professional) | واجهة المستخدم تفصل بين السياقين | ✅ Shared.UI |
| Notifications | إشعارات داخلية + Push (بدون إشعار المرسل) | ✅ (بعد استبعاد `senderProfileId`) |
| Auto-Reply | رد تلقائي من العيادة (موجود في الكيان، غير مفعّل) | 🟡 (المرحلة 2) |
| Messaging Policy | `PSP_ONLY` / `REGISTERED_ONLY` (TODO في `CreateConversationAsync`) | 🟡 (المرحلة 2) |
| Attachments | `MessageAttachments` (كيان موجود، لا Endpoint) | 🟡 (المرحلة 2) |
| Doctor Rating | `DoctorRating` (كيان موجود، لا UI) | 🟡 (المرحلة 2) |
| Conversation Duration | `ConversationDurationDays` (منطق موجود، لا يُفعَّل عند الإرسال) | 🟡 (المرحلة 2) |

---

## 🎯 الجزء الثاني: نموذج البيانات (Data Model)

### 2.1 الجداول الأساسية

| الجدول | الدور | الموقع |
|--------|-------|--------|
| `Conversations` | محادثة بين مريض ومنظمة (+ `SenderOrganizationID`) | `Domain/Entities/Messaging/` |
| `Messages` | رسالة داخل المحادثة | `Domain/Entities/Messaging/` |
| `MessageAttachments` | مرفقات (صور، ملفات) | `Domain/Entities/Messaging/` |
| `ClinicMessagingSettings` | إعدادات المراسلة لكل عيادة | `Domain/Entities/Messaging/` |
| `DoctorRatings` | تقييم الطبيب بعد انتهاء المحادثة | `Domain/Entities/Messaging/` |

### 2.2 الحقول الحرجة في `Conversation`

| العمود | النوع | الوصف |
|--------|-------|--------|
| `PatientProfileID` | int (FK) | المريض صاحب المحادثة |
| `OrganizationID` | int (FK) | المنظمة المستقبِلة |
| `SenderOrganizationID` | int? (FK) | المنظمة التي أُرسلت باسمها (NULL = شخصي) |
| `Status` | string | ACTIVE, ARCHIVED, CLOSED |
| `UnreadCountPatient` | int | عدد الرسائل غير المقروءة للمريض |
| `UnreadCountClinic` | int | عدد الرسائل غير المقروءة للعيادة |

### 2.3 الحقول الحرجة في `Message`

| العمود | النوع | الوصف |
|--------|-------|--------|
| `ConversationID` | int (FK) | المحادثة |
| `SenderProfileID` | int (FK) | من أرسل الرسالة فعلياً |
| `MessageType` | string | TEXT, IMAGE, FILE, VOICE |
| `IsReadPatient` | bool | هل قرأها المريض؟ |
| `IsReadClinic` | bool | هل قرأتها العيادة؟ |
| `IsDeletedPatient` | bool | حذفها المريض؟ |
| `IsDeletedClinic` | bool | حذفتها العيادة؟ |

### 2.4 مخطط ERD (مبسط)

```
Conversation (1) ─── (N) Message
  ├── PatientProfileID → UserProfile
  ├── OrganizationID → Organization
  ├── SenderOrganizationID → Organization (اختياري)
  └── Status / UnreadCounts

Message
  ├── ConversationID
  ├── SenderProfileID → UserProfile
  └── MessageType / Content / Attachments

ClinicMessagingSetting
  ├── ClinicID → Organization
  ├── AllowMessaging / MessagingPolicy
  ├── AllowedOrganizationTypes
  └── ConversationDurationDays
```

---

## 🎯 الجزء الثالث: فصل الهوية (Identity Isolation)

### 3.1 المبدأ

**`CurrentUserRole`** يُحدَّد بناءً على `currentUserId` (المُمرَّر من الـ Controller):

```csharp
var currentUserRole = currentUserId == conversation.PatientProfileID 
    ? "PATIENT" 
    : "CLINIC_STAFF";
```

**`DisplayName`** يُحدَّد بناءً على `CurrentUserRole`:

- **PATIENT**: يعرض `org.OrganizationNameAr` (الطرف الآخر = المنظمة).
- **CLINIC_STAFF**: يعرض `patient.GetFullName("ar")` (الطرف الآخر = المريض).

**`SenderDisplayName`** (داخل المحادثة) يُحدَّد بناءً على `Conversation.SenderOrganizationID`:

- **NULL**: يعرض `senderName` فقط (شخصي).
- **محدد**: يعرض `senderOrg.OrganizationNameAr (senderName)` (مهني).

### 3.2 الفصل في الواجهة (Tabs)

`ConversationsListPage.razor` تفصل بين:

- **تبويب "شخصي"**: `_personalConversations` — من `api/messaging/conversations/my-patient-conversations`.
- **تبويب "مهني"**: `_orgConversations` — من `api/messaging/conversations/organization/{orgId}` لكل منظمة.

**تبويب "مهني" يظهر فقط إذا كان المستخدم عضوًا في منظمة واحدة على الأقل** (`_hasOrganizations`).

### 3.3 الفصل في الـ API

- `GetPatientConversationsAsync(patientProfileId, page, pageSize)` — ترجع محادثات المريض فقط.
- `GetClinicConversationsAsync(clinicId, currentUserId, page, pageSize)` — ترجع محادثات العيادة، **مع استبعاد** `PatientProfileID == currentUserId` (لأنها شخصية) و`SenderOrganizationID != null` (لأنها B2B).

---

## 🎯 الجزء الرابع: دورة حياة المحادثة (Conversation Lifecycle)

### 4.1 إنشاء محادثة شخصية (من مريض إلى عيادة)

```
1. المريض يفتح DoctorProfilePage (من البحث)
   ↓
2. يملأ نموذج الحجز (اليوم، السبب، ملاحظات)
   ↓
3. SendBookingRequest():
   - POST /api/messaging/conversations { organizationId, senderOrganizationId = null }
   ↓
4. ConversationService.CreateConversationAsync():
   - التحقق من ClinicMessagingSettings (AllowMessaging, Policy)
   - GetConversationBetweenAsync(patientProfileId, clinicId, senderOrganizationId = null)
   - إذا وُجدت: return existing
   - إن لم توجد: إنشاء Conversation (SenderOrganizationID = null)
   ↓
5. POST /api/messaging/messages { conversationId, senderProfileId, content }
   ↓
6. MessageService.SendMessageAsync():
   - إنشاء Message (SenderProfileID = patientProfileId)
   - تحديث UnreadCountClinic++
   - NotifyOrganizationMembersAsync(organizationId, ..., senderProfileId) — استبعاد المرسل
   ↓
7. العيادة تستقبل الإشعار (داخلي + Push)
```

### 4.2 إنشاء محادثة مهنية (من عضو عيادة إلى مريض)

```
1. العضو يفتح ConversationsListPage → تبويب "مهني"
   ↓
2. يختار محادثة موجودة (من GetClinicConversationsAsync)
   ↓
3. يكتب رسالة → SendMessage:
   - إذا ConversationId > 0: POST /api/messaging/messages مباشرة
   - senderOrganizationId = CurrentOrganizationState.OrganizationId (من MessagingHubFlow)
   ↓
4. MessageService.SendMessageAsync():
   - senderRole = "CLINIC_STAFF" (لأن SenderProfileID != PatientProfileID)
   - إنشاء Message (SenderProfileID = memberProfileId)
   - تحديث UnreadCountPatient++
   - إشعار المريض (داخلي + Push)
```

### 4.3 عرض المحادثة (ChatPage.razor)

```
1. ChatPage يستقبل ConversationId + SenderOrganizationId
   ↓
2. LoadMessages():
   - GET /api/messaging/messages/conversation/{id}?page=1&pageSize=50
   ↓
3. DeriveDisplayNameFromMessages():
   - يحدد اسم الطرف الآخر (بناءً على SenderRole)
   ↓
4. عرض الرسائل:
   - isMine = message.SenderProfileId == currentUserId
   - message.SenderDisplayName (شخصي أو "المنظمة (الاسم)")
```

---

## 🎯 الجزء الخامس: الإشعارات (Notifications)

### 5.1 المبدأ

**لا يُشعَر المرسل برسالته.** في `NotifyOrganizationMembersAsync`، يتم استبعاد `senderProfileId`:

```csharp
var memberships = await _orgMembershipService.GetAllAsync(
    m => m.OrganizationID == organizationId 
      && m.IsActive 
      && m.UserProfileID != senderProfileId);
```

### 5.2 تدفق الإشعار

- **رسالة من مريض**: `NotifyOrganizationMembersAsync(orgId, ..., senderProfileId)` → إشعار لكل عضو (ما عدا المرسل).
- **رسالة من عضو عيادة**: `_notificationService.CreateNotificationAsync(patientProfileId, ...)` + `_pushNotificationService.SendToUserAsync(patientProfileId, ...)` → إشعار للمريض فقط.

---

## 🎯 الجزء السادس: الملفات المتأثرة (Files Map)

### 6.1 Backend (API)

| الملف | الدور |
|-------|-------|
| `Api.Web/Controllers/Messaging/MessagesController.cs` | Endpoints للرسائل (Send, Get, Delete) |
| `Api.Web/Controllers/Messaging/ConversationsController.cs` | Endpoints للمحادثات (Create, Get, Close) |

### 6.2 Application / Infrastructure

| الملف | الدور |
|-------|-------|
| `Application/Services/Messaging/ConversationService.cs` | إدارة المحادثات + `MapToResponseDto` |
| `Application/Services/Messaging/MessageService.cs` | إدارة الرسائل + الإشعارات |
| `Application/Services/Messaging/ClinicMessagingSettingService.cs` | إعدادات المراسلة |
| `Domain/Interfaces/Messaging/IConversationRepository.cs` | واجهة المستودع |
| `Domain/Interfaces/Messaging/IMessageRepository.cs` | واجهة المستودع |
| `Infrastructure/Repositories/Messaging/ConversationRepository.cs` | تنفيذ المستودع |
| `Infrastructure/Repositories/Messaging/MessageRepository.cs` | تنفيذ المستودع |

### 6.3 Shared.UI (Client)

| الملف | الدور |
|-------|-------|
| `Shared.UI/Components/Messaging/MessagingHubPage.razor` | الحاوية الرئيسية (Tabs + ChatPage) |
| `Shared.UI/Components/Messaging/ConversationsListPage.razor` | قائمة المحادثات (شخصي / مهني) |
| `Shared.UI/Components/Messaging/ChatPage.razor` | صفحة المحادثة |
| `Shared.UI/Components/Messaging/MessagingSettingsPage.razor` | إعدادات المراسلة (للعيادة) |

### 6.4 Mobile (MAUI)

| الملف | الدور |
|-------|-------|
| `Mobile/Features/Shared/Views/MessagingHubFlow.xaml.cs` | حاوية `MessagingHubPage` (نمط ذهبي — `IQueryAttributable`) |
| `Mobile/Features/Shared/Views/MessagingSettingsFlow.xaml.cs` | حاوية `MessagingSettingsPage` |

---

## 🎯 الجزء السابع: المشاكل المعروفة (Known Issues)

| # | المشكلة | السبب | الحل المقترح | الحالة |
|---|---------|-------|--------------|--------|
| 1 | رسالة شخصية تظهر لزملاء العيادة | `GetClinicConversationsAsync` لا تفلتر `SenderOrganizationID` | فلترة `PatientProfileID != currentUserId` + `SenderOrganizationID == null` | ✅ مُصلح |
| 2 | `CurrentUserRole` دائمًا `CLINIC_STAFF` | `currentUserId` غير مُمرَّر | تمرير `currentUserId` إلى `MapToResponseDto` | ✅ مُصلح |
| 3 | اسم المرسل يظهر كاسم منظمة | `MessageService.MapToResponseDto` يأخذ أول عضوية | استخدام `Conversation.SenderOrganizationID` | ✅ مُصلح |
| 4 | `SenderOrganizationID` لا يُملأ | `ChatPage.SendMessage` لا يمرره | تمرير `SenderOrganizationId` من `MessagingHubFlow` | ✅ مُصلح |
| 5 | الإشعار يصل للمرسل | `NotifyOrganizationMembersAsync` لا يستبعد المرسل | استبعاد `senderProfileId` | ✅ مُصلح |
| 6 | تبويب "مهني" يظهر للمستخدم العادي | لا يوجد فلتر | `_hasOrganizations` | ✅ مُصلح |
| 7 | الرد التلقائي غير مفعّل | `AutoReplyMessage` موجود، لا يُستخدم | إضافة `AutoReply` في `SendMessageAsync` | 🟡 (المرحلة 2) |
| 8 | سياسة المراسلة غير مفعّلة | `MessagingPolicy` TODO | التحقق من `PSP_ONLY` / `REGISTERED_ONLY` | 🟡 (المرحلة 2) |
| 9 | مدة المحادثة لا تُفعَّل | `ConversationDurationDays` لا يُفحص عند الإرسال | إضافة فحص في `SendMessageAsync` | 🟡 (المرحلة 2) |
| 10 | المرفقات غير مدعومة | `MessageAttachments` كيان موجود، لا Endpoint | إضافة `UploadAttachment` + `GetAttachments` | 🟡 (المرحلة 2) |
| 11 | التقييم غير مدعوم | `DoctorRating` كيان موجود، لا UI | إضافة `RateDoctor` في `ChatPage` | 🟡 (المرحلة 2) |

---

## 🎯 الجزء الثامن: خطة التنفيذ (Roadmap)

| # | المهمة | الأولوية | الحالة |
|---|--------|---------|--------|
| 1 | إصلاح فصل الهوية (`currentUserId` + `SenderOrganizationID`) | 🔴 عالية | ✅ |
| 2 | إضافة تبويبات "شخصي / مهني" | 🔴 عالية | ✅ |
| 3 | استبعاد المرسل من الإشعارات | 🔴 عالية | ✅ |
| 4 | إخفاء تبويب "مهني" للمستخدم العادي | 🟠 متوسطة | ✅ |
| 5 | تفعيل الرد التلقائي (`AutoReplyMessage`) | 🟠 متوسطة | ⏳ |
| 6 | تفعيل سياسة المراسلة (`PSP_ONLY` / `REGISTERED_ONLY`) | 🟠 متوسطة | ⏳ |
| 7 | تفعيل مدة المحادثة (`ConversationDurationDays`) | 🟠 متوسطة | ⏳ |
| 8 | إضافة Endpoint للمرفقات | 🟡 منخفضة | ⏳ |
| 9 | إضافة UI للتقييم (`DoctorRating`) | 🟡 منخفضة | ⏳ |
| 10 | دعم B2B (Rep ↔ Pharmacy) | 🟡 منخفضة | ⏳ |

---

## 🔗 الجزء التاسع: روابط ذات صلة

- `01-ARCHITECTURE.md` — الهيكل المعماري
- `02-identity-Authentication.md` — الهوية والمصادقة
- `13-maui-development-guide.md` — تطوير MAUI (النمط الذهبي لـ `BlazorWebView`)
- `26-CMS-DATA-ENTRY.md` — نمط مماثل (SourceEntityID + BusinessUnitTypeID)

---

## 📝 الجزء العاشر: سجل التغييرات

| الإصدار | التاريخ | التغييرات |
|---------|---------|-----------|
| 1.0 | 5 ديسمبر 2026 | الإصدار الأولي — مسودة بعد إصلاحات فصل الهوية والتبويبات |

---

© 2026 RubikCare — للاستخدام الداخلي
```
