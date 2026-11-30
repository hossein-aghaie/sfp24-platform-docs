# چرخه داده و عملیات و ماتریس شواهد هسته

مبنا: Commit ثابت محصول 19e7678f73351253adb7191a40b11b0cede967ea. ادامه [ردیابی مسیرهای اجرایی](02-core-execution-traces.fa.md). بررسی استاتیک است؛ هیچ آزمون مستقل اجرا نشده است.

## ۱. مسیرهای دریافت و مصرف داده

[Ingest API](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/services/ingest/server/app.ts#L242-L263) مسیر دریافت و دریافت/تأیید فرمان دستگاه دارد. [Delivery](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/services/ingest/server/delivery.ts#L25-L110) نمونه Outbox را از ذخیره محلی می‌خواند، شناسه رخداد را به عنوان Idempotency-Key می‌فرستد، رسید مقصد را اعتبارسنجی می‌کند و خطا را با تأخیر افزایشی تا هشت تلاش مدیریت می‌کند. در قالب generic پاسخ باید accepted=true و event_id منطبق داشته باشد؛ تعارض قالب شمارش به needs_review می‌رود. این رفتار تحویل تضمین‌شده دقیقاً یک‌بار نیست؛ مقصد نیز باید تکرار را مدیریت کند.

[Telemetry read](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/telemetry/read.ts#L4-L168) نمونه‌ها را با تعریف سیگنال و وضعیت منبع می‌خواند، داده صفر را از مفقود جدا می‌کند، نمونه متعارض را حذف می‌کند و دقیقه تکراری را خطا می‌داند. شمارش پردازش و ضایعات مستقل‌اند؛ بازه ناقص یا عبور از تغییر Binding به unavailable می‌رسد.

[Parameter resolver](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/production/parameter-inputs.ts#L156-L260) نسخه پارامتر، منبع، نسخه قرارداد سیگنال، بازه اعتبار و فرمول تبدیل را بررسی می‌کند. انتخاب صریح manual به Binding قدیمی برنمی‌گردد. [resolveCount](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/data-hub/production-source.ts#L5-L105) ابتدا Parameter، سپس Telemetry و سپس Legacy Hub را بررسی می‌کند.

```mermaid
flowchart TD
 A[Ingest API] --> B[Outbox delivery]
 B --> C[Destination receipt]
 D[Telemetry samples] --> E[Telemetry resolver]
 D --> F[Parameter resolver]
 G[Legacy Hub] --> H[Legacy resolver]
 E --> I[resolveCount]
 F --> I
 H --> I
 I --> J[Production evidence]
```

دو مسیر بالا عمداً با خط فرضی به هم متصل نشده‌اند: مسیر دقیق writer مقصد تا telemetry_samples هنوز ردیابی نشده است. وجود قرارداد مشترک telemetry-contract در درخت سورس، اثبات اجرای همه قرارداد نیست.

**نامزد تعمیم:** قرارداد منبع، نوع/واحد، کیفیت، زمان، منشأ، تبدیل و Evidence؛ نه تعمیم اجباری شمارش دقیقه‌ای به همه داده‌ها. برای داده لحظه‌ای، رخداد، وضعیت، فایل و داده محاسباتی باید semantics مستقل بررسی شود.

## ۲. چرخه ثبت عملیات بدون BPMN

![چرخه ثبت و اصلاح گزارش](../assets/production-lifecycle.svg)

[ProductionService.create/update/submit](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/production/service.ts#L624-L795) نمونه واقعی چرخه مستقل از موتور فرایند است:

```mermaid
stateDiagram-v2
 [*] --> Draft: create
 Draft --> Draft: update
 Draft --> Submitted: submit
 Submitted --> Submitted: authorized correction
```

- ایجاد با clientKey و fingerprint انجام می‌شود؛ تکرار همان درخواست همان رکورد را برمی‌گرداند و تعارض Actor یا محتوا 409 است.
- پیش‌نویس متعلق به ایجادکننده است؛ تغییر با Version و Scope کنترل می‌شود.
- ثبت نهایی اعتبارسنجی کامل دارد؛ اصلاح ثبت نهایی مجوز production.correct و دلیل می‌خواهد.
- اصلاح before/after را در report_revisions نگه می‌دارد و درخواست‌های اصلاح باز را handled می‌کند.
- [writeLines](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/production/service.ts#L478-L620) شواهد شمارش و claim نمونه‌ها را ثبت می‌کند. این منطق تخصصی است، نه موتور عمومی فرم.
- [requestCorrection](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/operations/production/service.ts#L809-L827) درخواست اصلاح ثبت می‌کند؛ این معادل Approval عمومی یا تخصیص Human Task نیست.

نامزدهای تحقیق: lifecycle قابل تعریف، transition مجاز، idempotency، optimistic concurrency، Audit و revision، مالکیت رکورد، قواعد ثبت نهایی و ثبت شواهد. لازم نیست همه چرخه‌ها به BPMN تبدیل شوند.

## ۳. مرز Workflow

[WorkflowWorkspace](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/web/src/workflow/WorkflowWorkspace.vue#L57-L66) وضعیت را در Local Storage نگه می‌دارد. [publish/run/startCase/completeCase](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/web/src/workflow/WorkflowWorkspace.vue#L199-L246) نسخه آزمایشی مرورگر، paused، ایجاد case با UUID و ثبت outcome را تغییر می‌دهد. در این مسیر فراخوانی موتور، claim سمت سرور، کنترل همزمانی task و اتصال به حساب محصول دیده نمی‌شود.

نتیجه: Editor و Preview قابل بررسی برای استفاده مجددند، اما اجرای واقعی BPMN و قرارداد User Task باید مستقل طراحی/ارزیابی شوند. Operaton یک گزینه باز است؛ نه الزام و نه انتخاب نهایی. فعالیت مستقل تولید نشان می‌دهد نبود موتور نباید مانع تعریف فعالیت غیر فرایندی شود.

## ۴. ماتریس تمام نیازمندی‌های فعلی

Challenge اکنون ۲۵ شناسه RQ دارد (نه ۲۰). وضعیت «جزئی» یعنی شاهد سورس برای بخشی از نیاز، نه پذیرش کامل. «نامعلوم» یعنی شواهد کافی در مسیرهای بررسی‌شده نداریم. هیچ ردیف آزموده مستقل نیست.

| شناسه | وضعیت شواهد | شاهد یا شکاف اصلی |
|---|---|---|
| RQ-01 | جزئی | Desk قابل ذخیره؛ راهکار عمومی بدون کد اثبات نشده |
| RQ-02 | جزئی | فیلد شخص؛ مدل و رابطه عمومی نامعلوم |
| RQ-03 | جزئی | شناسه Desk و تخصیص حساب واقعی |
| RQ-04 | جزئی | برنامه زمانی و Context جدا؛ حضور/قواعد پویا نامعلوم |
| RQ-05 | جزئی | Parameter/Telemetry/Legacy و Evidence تخصصی |
| RQ-06 | جزئی | کاتالوگ ثابت و Preview؛ ترکیب عمومی نامعلوم |
| RQ-07 | جزئی | Production report/lines و اعتبارسنجی سرور؛ فرم عمومی نامعلوم |
| RQ-08 | جزئی | فعالیت مستقل تولید واقعی در سورس؛ BPMN runtime اثبات نشده |
| RQ-09 | جزئی | چرخه گزارش و اصلاح؛ ارجاع و claim عمومی نامعلوم |
| RQ-10 | جزئی | occurrence برنامه و تعارض؛ طبقه‌بندی توقف نامعلوم |
| RQ-11 | جزئی | summary تولید و aggregation سیگنال؛ KPI عمومی نامعلوم |
| RQ-12 | جزئی | ingest/outbox؛ trigger/action کسب‌وکاری عمومی نامعلوم |
| RQ-13 | جزئی | endpoint فرمان و ack؛ کنترل و lifecycle کامل فرمان هنوز بررسی نشده |
| RQ-14 | نامعلوم | ترکیب مستقل راهکارها و قرارداد وابستگی |
| RQ-15 | جزئی | Desk Studio و Workflow Preview؛ تولید جزئی قابل اصلاح نامعلوم |
| RQ-16 | جزئی | Version conflict و revision گزارش؛ انتشار/rollback عمومی نامعلوم |
| RQ-17 | جزئی | Scope و Gate و اتصال tenant؛ تست منفی مستقل اجرا نشده |
| RQ-18 | جزئی | retry، idempotency، conflict، Evidence و Audit تخصصی |
| RQ-19 | جزئی | سابقه migration در ممیزی مبنا؛ آزمون مهاجرت آینده لازم |
| RQ-20 | نامعلوم | آزمون مدیر واقعی، موبایل و RTL انجام نشده |
| RQ-21 | نامعلوم | منشأ جزء تولیدشده و reconciliation |
| RQ-22 | جزئی | تخصیص مستقیم حساب؛ گروه/مسئولیت و حل تعارض نامعلوم |
| RQ-23 | جزئی | نسخه پارامتر و Desk؛ نسخه‌بندی تعریف عمومی نامعلوم |
| RQ-24 | نامعلوم | انتقال بسته تعریف و کشف وابستگی |
| RQ-25 | نامعلوم | Composer هوشمند محدود و اعتبارسنجی انتشار |

منابع ردیف‌های Desk، هویت و زمان‌بندی: [گزارش خط مبنا](01-core-baseline-audit.fa.md) و [ردیابی اجرایی](02-core-execution-traces.fa.md). این ماتریس باید با شواهد جدید به‌روزرسانی شود؛ درصد پوشش معماری از آن استخراج نمی‌شود.

## ۵. ادامه تحقیق

قبل از بستن ممیزی هسته: writer مقصد و provisioning، مسیر کامل command/ack، رندر Desk، تست‌های منفی مجوز و migration بررسی شوند. در تحقیق بیرونی، واحد مقایسه سازوکار است: مدل داده، Composer، runtime، context، task، event، قرارداد منبع، version و انتقال بسته. گزینه حفظ، توسعه یا جایگزینی هسته برای هر سازوکار باز است. هیچ Proposal قبلی مبنا نیست.
