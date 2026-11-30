# ردیابی مسیرهای اجرایی هسته — گذر پنجم

مبنا: Commit ثابت `19e7678f73351253adb7191a40b11b0cede967ea`. ادامه [ممیزی خط مبنا](01-core-baseline-audit.fa.md). این گزارش ردیابی استاتیک مسیرهای منتخب است، نه اجرای E2E. هدف تشخیص مرز قابلیت عمومی و پیاده‌سازی تخصصی است؛ حفظ هسته الزامی نیست.

## ۱. تعریف، تخصیص و مصرف Desk

![مسیر تعریف و تخصیص میز](../assets/desk-execution.svg)

```mermaid
flowchart TD
 A[DeskStudioPreview] --> B[PUT company/desks]
 B --> C[DeskAssignments.save]
 C --> D[company_work_desks]
 E[UserDeskAssignment] --> F[PUT users/id/desks]
 F --> G[DeskAssignments.assign]
 G --> H[company_user_workspaces]
 D --> I[WorkspaceService.read]
 H --> I
 I --> J[workspaceAccess]
 J --> K[tenant-shell]
```

| مرحله | شاهد مستقیم | رفتار و محدودیت |
|---|---|---|
| طراحی | [DeskStudioPreview](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/web/src/company/DeskStudioPreview.vue#L49-L98) | خواندن و ذخیره از API؛ انتخاب تجهیز و capture در UI نمونه است |
| API | [operations/http](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/http.ts#L268-L293) | استخراج Actor، محدودیت اندازه درخواست و نرخ |
| ذخیره | [DeskAssignments.save](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/desk-assignments.ts#L40-L97) | users.manage، اعتبارسنجی تعریف ثابت، قفل شرکت، تعارض نسخه 409، نام یکتا، منع آرشیو میز تخصیص‌یافته، Audit |
| تخصیص | [DeskAssignments.assign](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/desk-assignments.ts#L108-L162) | حداکثر ۲۰ میز، شناسه‌های یکتا، میز شروع معتبر، کنترل میز فعال همان شرکت، ذخیره سیاست کاربر |
| خواندن | [WorkspaceService.read](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/workspaces.ts#L25-L81) | ترکیب نقش، قواعد مجوز، ماژول، سیاست، ترجیحات و تعریف میز فعال |
| مصرف | [tenant-shell](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/web/src/company/tenant-shell.ts#L33-L65) | دریافت effective و ساخت ناوبری؛ اجرای واقعی همه اجزای Desk از این مسیر اثبات نشده |

**شکاف:** Version در این مسیر کنترل هم‌زمانی و افزایش شماره نسخه رکورد است؛ تاریخچه کامل نسخه‌های قابل انتشار، بازگشت و تثبیت وابستگی‌های تعریف از این مسیر اثبات نمی‌شود. API مدل Workspace را مستقیماً از مسیر web وارد می‌کند. قرارداد مستقل یا بسته مشترک نسخه‌دار یکی از گزینه‌های تحقیق است، نه تصمیم مصوب.

## ۲. هویت و مجوز: سه سطح مستقل

[master/service](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/master/service.ts#L136-L186) ارتباط Person با Account و عضویت گروه را می‌خواند. تغییر پیوند حساب در [همان سرویس](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/master/service.ts#L566-L591) نیازمند users.manage و بررسی حساب همان شرکت و یکتایی پیوند است.

[access.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/platform/identity/access.ts#L20-L40) نقش و قواعد اختصاصی را از دیتابیس می‌خواند. [permitted](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/web/src/company/access-policy.ts#L34-L58) در صورت نبود قواعد اختصاصی از نقش استفاده می‌کند؛ در صورت وجود قواعد، Allow منطبق لازم است و Deny منطبق مقدم است. Scope فعلی شرکت، سایت، ناحیه و تجهیز است.

[WorkspaceService.guard](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/workspaces.ts#L268-L273) وجود صفحه مجاز را کنترل می‌کند. [ProductionService](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/production/service.ts#L34-L69) جداگانه entitlement و مجوز عملیاتی را بررسی می‌کند.

بنابراین سه سطح باید تفکیک شوند: امکان دسترسی به UI، مجوز انجام Action روی داده مشخص، و شرایط کسب‌وکاری انجام کار. عضویت گروه یا نمایش میز به‌تنهایی مجوز عملیات نیست. تعمیم Scope به رکوردهای شرکت‌تعریف و شرایط زمانی نیازمند طراحی و تست منفی است.

## ۳. Data Hub و ثبت تولید: نمونه واقعی قرارداد منبع

```mermaid
flowchart TD
 A[resolveCount] --> B[Parameter source]
 B -->|no result| C[Telemetry source]
 C -->|no result| D[Hub binding]
 D --> E[Evidence preview]
 E --> F[Production normalize]
 F --> G[Revalidate evidence]
 G --> H[Report persistence]
```

[resolveCount](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/data-hub/production-source.ts#L5-L105) ابتدا Parameter، سپس Telemetry و سپس Binding قدیمی Hub را بررسی می‌کند. نبود Binding به حالت manual می‌رسد؛ وجود Binding با داده ناقص یا تعارض به connected/unavailable می‌رسد. این تفاوت دقیقاً برای سناریوی گزارش اپراتور ارزش دارد.

در [ProductionService.normalize](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/production/service.ts#L320-L430):
- Evidence به Actor، تجهیز، قطعه، عملیات و بازه مرتبط است؛ انقضا و تغییر داده بررسی می‌شود.
- شمارش ضایعات متصل با مقدار دستی متناقض پذیرفته نمی‌شود؛ تعداد سالم از کل و ضایعات محاسبه می‌شود.
- اگر منبع متصل باشد، حذف Evidence و ورود دستی بدون Override پذیرفته نمی‌شود.
- Override مجوز مستقل و دلیل حداقل هشت کاراکتر می‌خواهد.
- Evidence نگهداری‌شده گزارش ثبت نهایی در مسیر مشخص frozen است.

این رفتار اکنون در سرویس تخصصی تولید است. نامزد تعمیم: قرارداد نوع و واحد داده، وضعیت منبع، بازه اعتبار، منشأ، Snapshot، اعتبارسنجی مجدد و Override مجاز. نباید اولویت ثابت سه منبع یا قواعد pcs را بدون تحلیل به همه راهکارها تعمیم داد.

## ۴. زمان‌بندی و زمینه

[time-planning-store](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/time-planning-store.ts#L77-L143) برنامه‌های افراد در بازه را می‌خواند، occurrenceها را محاسبه و تعارض را گزارش می‌کند. در مقابل [tenant-shell.loadContext](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/web/src/company/tenant-shell.ts#L66-L88) از operations/context استفاده می‌کند. [master.context](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/master/service.ts#L693-L770) منابع فعال و اطلاعات پایه را با مجوز و ماژول فیلتر می‌کند.

این دو مسیر از نظر معنایی متفاوت‌اند: برنامه زمانی پیش‌بینی‌شده و کاتالوگ منابع قابل دسترسی. در مسیرهای خوانده‌شده اتصال مستقیم occurrence به تصمیم نمایش Desk یا اجازه ثبت گزارش مشاهده نشد. برای اثبات حضور واقعی، مسئولیت تجهیز و وضعیت آماده‌باش باید منابع مستقل تعریف و مسیرهای دیگر بررسی شوند.

## ۵. ماتریس شکاف و آزمون

| قابلیت | شاهد فعلی | آزمون پذیرش بعدی |
|---|---|---|
| RQ-03 شناسه و تخصیص | سورس ذخیره و انتساب | ساخت میز، دو حساب، reload، تعارض نسخه و آرشیو |
| RQ-04 زمینه پویا | سورس زمان‌بندی و context جدا | تغییر شیفت/تجهیز بدون تغییر تعریف؛ کنترل سرور |
| RQ-05 منبع داده | سورس resolveCount و Evidence | نبود منبع، قطعی، تغییر بازه، ضایعات متصل، Override |
| RQ-06 ترکیب UI | کاتالوگ ثابت | افزودن جزء معتبر شرکت‌تعریف بدون تغییر کد |
| RQ-16 انتشار و نسخه | کنترل تعارض رکورد | انتشار نسخه مستقل، وابستگی ثابت و rollback |
| RQ-17 امنیت | قواعد scoped و Gate | درخواست مستقیم API، حساب دیگر، Scope دیگر، لغو مجوز |
| RQ-18 تاب‌آوری | شواهد شمارش و Audit | داده ناقص، تکرار، تغییر منبع، ثبت تاریخچه |
| RQ-08/09 فعالیت و Task | گزارش خط مبنا؛ بررسی تکمیلی لازم | اجرای فعالیت مستقل و Human Task واقعی با حساب محصول |

## ۶. حدود و ادامه

این گذر مسیرهای منتخب Desk، مجوز، منبع شمارش و زمینه را از روی سورس ثابت ردیابی کرد. مسیر ingest تا measurement، مسیر کامل رندر Desk، تست‌های اجرایی و موتور BPMN هنوز کامل ردیابی نشده‌اند. هیچ تستی اجرا نشده و هیچ تغییر سورس محصول انجام نشده است. CORE-01 تا CORE-08 همچنان بازند؛ این گزارش پیشرفت جزئی آنهاست، نه بستن ممیزی.

مرحله بعد: ردیابی ingest و parameter/telemetry، lifecycle گزارش و Work، بررسی مسیرهای واقعی Workflow و تکمیل ماتریس شواهد همه RQها؛ سپس مقایسه مستقل سازوکارهای متن‌باز.
