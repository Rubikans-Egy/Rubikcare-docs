# RubikCare — منصة صحية متكاملة

## 📌 نظرة عامة (Overview)
RubikCare هي منصة رقمية متكاملة تهدف إلى توحيد إدارة المرضى، ومقدمي الرعاية (أطباء، صيادلة، مندوبين)، وبرامج دعم المرضى (PSP) في منظومة واحدة. تعتمد المنصة على **Clean Architecture** لضمان فصل واضح للمسؤوليات، وقابلية عالية للتطوير، وسهولة في الصيانة والاختبار.

## 🏗️ الهيكل المعماري (Architecture)
تمتد المنصة عبر **9 مشاريع** (وفقاً لوثيقة `01-ARCHITECTURE.md`):
- **Core Layers:** `Domain`, `Application`, `Infrastructure`.
- **Presentation & API:** `Api.Web` (نقطة النهاية الموحدة REST API).
- **Client Applications:** `RubikCare.Web` (Blazor Server), `RubikCare.PWA` (Blazor WASM), `RubikCare.Mobile` (MAUI).
- **Shared & Testing:** `RubikCare.Shared.UI` (مكتبة مكونات Razor), `RubikCare.Tests` (xUnit).

## 🎯 الرؤية الحالية (Current Vision)
المنصة في مرحلة **Pre-Launch — MVP Completion**. الأهداف الحالية (وفقاً لـ `00B-PROJECT-BACKLOG.md`):
- إكمال **Notification Hub** (S09).
- إكمال واجهات **Clinic Integration** (S10).
- تحسين **Commerce B2B** (S11).
- إغلاق فجوات **PSP Cycle** (S12).
- الاستعداد لـ **Production Launch** (S15).

## ✅ ما تم إنجازه مؤخراً (Recent Achievements — S08.1)
- إصلاح مشكلة "الصفحة البيضاء" في `ClinicVisitConfirmPage` (MAUI) باستخدام النمط الذهبي (`IQueryAttributable` + `[Parameter]`).
- إصلاح 401 Unauthorized في `ConfirmVisit` (استخدام `userProfileId` بدلاً من `ClaimTypes.NameIdentifier`).
- إضافة **عداد الزيارات** (`VisitsCount`) لكارت المريض في `ClinicPatientsList.razor`.
- تطبيق قاعدة **7 أيام كحد أدنى** بين الزيارات.
- تأسيس **نموذج البيانات المرنة** (`PatientRequiredDataEntry`) وربطه بتدفق الاشتراك.
- تأسيس **محرك التذكيرات التعليمية** (Educational Reminders Engine) بناءً على `PSPProgramLink` (`IsScheduled`, `TriggerType`, `AnchorDataEntryID`).
- إنشاء `EducationalReminderJob` (Hangfire) لإرسال الإشعارات.

## 📚 الوثائق الأساسية (Key Documents)
| الوثيقة | الموضوع |
|---|---|
| `01-ARCHITECTURE.md` | الهيكل المعماري + `Program.cs`. |
| `03-dynamic-menus.md` | نظام القوائم الديناميكية والصلاحيات. |
| `05-psp-system.md` | نظام دعم المرضى (PSP). |
| `06-points.md` | نظام النقاط وروبيكا. |
| `13-maui-development-guide.md` | تطوير تطبيق MAUI (النمط الذهبي). |
| `00B-PROJECT-BACKLOG.md` | سجل المهام الحية (Sprints). |
| `last-session-summary.md` | ملخص آخر جلسة تطوير. |

## 🛠️ التقنيات المستخدمة (Tech Stack)
- **.NET 10** (ASP.NET Core 10, EF Core 10).
- **Blazor** (Server + WebAssembly).
- **.NET MAUI** (Android, iOS).
- **SQL Server**.
- **Hangfire** (Background Jobs).
- **xUnit + Moq** (Testing).

## 📌 قواعد ذهبية للمساهمين (Golden Rules)
- ❌ لا تعدل Migration قديم — Migration جديد فقط.
- ✅ استخدم `IGenericService<T>` بدلاً من `DbContext` مباشرة (إلا في الحالات المعقدة).
- ✅ استخدم `N''` للعربية في SQL.
- ✅ استخدم `MERGE` بدلاً من `INSERT/UPDATE` المنفصلة.
- ✅ استخدم `T("KEY")` للترجمة.
- ✅ الوثيقة تطابق الكود (أي تعارض يُحلّ لصالح الكود).

## 🔗 روابط سريعة (Quick Links)
- [الوثائق الكاملة](https://github.com/Rubikans-Egy/Rubikcare-docs/tree/main/docs).
- [آخر جلسة تطوير](https://github.com/Rubikans-Egy/Rubikcare-docs/blob/main/last-session-summary.md).
- [سجل المهام الحية](https://github.com/Rubikans-Egy/Rubikcare-docs/blob/main/docs/00B-PROJECT-BACKLOG.md).

---
© 2026 RubikCare — للاستخدام الداخلي.
