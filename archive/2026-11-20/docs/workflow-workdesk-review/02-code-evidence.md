<div dir="rtl" align="right">

# شواهد بررسی کد و مرز ادعاها

**وضعیت:** مشاهدهٔ کد؛ تصمیم معماری یا اثبات اجرای سرتاسری نیست.  
**تاریخ:** ۲۰۲۶-۱۱-۱۸  
**مخزن کد:** `hossein-aghaie/sfp24-platform`  
**پروندهٔ بررسی تاریخی:** «بررسی اتصال کارتابل و فرایند»  
**HEAD محلی:** `75b46883c9ff4f3101dde62fae261dfacabf4720`  
**main محلی:** `df32affcebd20fc1494dade2323356ad334152b3`  
**مبنای مخزن مستندات پیش از این ثبت:** `de04fc73a61f65191e328679a56a16f5c670ae70`

## محدودیت مهم نسخه‌ها

پوشهٔ کاری کد تمیز نبود. تغییرهای ذخیرهٔ فایل، منو، نمای صفحه و BPMN تعمیرات، شامل فایل‌های تغییریافته یا ثبت‌نشده‌اند. بنابراین لینک یک فایل به HEAD، اثبات وجود تغییرات جدیدِ محلی در GitHub نیست.

[فهرست هش منابع بررسی‌شده](source-manifest.json) اثرانگشت محتوای محلی را نگه می‌دارد. این فهرست جای آرشیو کد را نمی‌گیرد. این مأموریت کد را Commit/Push نکرده است. main با برنچ توسعه یکسان نیست: مقایسهٔ محلی main..HEAD، ۱۹ فایل و ۱۸۷۶ خط افزوده و ۱۰ خط حذف‌شده نشان داد؛ تغییرات ثبت‌نشده جدا هستند. این عدد بررسی رفتاری همهٔ خطوط نیست.

## یافته‌های قابل اتکا

| شناسه | مشاهدهٔ واقعی | شاهد و حد استفاده |
|---|---|---|
| E01 | افراد، منابع، محل، شیفت و تقویم جداول مشخص دارند. فرد می‌تواند حساب ورود مرتبط و شیفت پیشنهادی داشته باشد. | [apps/api/migrations/postgres/001-tenant.sql](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/migrations/postgres/001-tenant.sql)؛ [apps/web/src/company/definition-catalog.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/web/src/company/definition-catalog.ts) بخش‌های people/shifts. شیفت پیشنهادی، برنامهٔ مسئولیت زمان‌مند نیست. |
| E02 | کنترل دسترسی سمت سرور، قواعد allow/deny و دامنهٔ شرکت/محل/ناحیه/منبع موجود است. مسیر اتصال tenant هویت شرکت و metadata را بررسی می‌کند. | [apps/api/src/platform/identity/access.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/platform/identity/access.ts)، توابع demand/resolveAccess؛ [apps/api/src/platform/storage/tenant-storage.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/platform/storage/tenant-storage.ts)، connection. مجوزهای جدید Workflow هنوز از این نتیجه حاصل نمی‌شوند. |
| E03 | تعریف میز در company_work_desks و تخصیص deskIds/primaryDeskId به کاربر، با version و audit وجود دارد. | [apps/api/src/operations/desk-assignments.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/operations/desk-assignments.ts)، save/assign؛ [apps/api/src/operations/workspaces.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/operations/workspaces.ts)، read/savePolicy. API در operations/http.ts زیر /company/desks و /users/:id/desks ثبت شده است. این تخصیص، مسئولیت دستگاه در زمان نیست. |
| E04 | محتوای میز هنوز کاتالوگ ویجت و module ثابت دارد؛ بعضی future هستند. AssignedDesk، DeskExperiencePreview را نمایش می‌دهد و صریحاً داده را نمایشی اعلام می‌کند. | [apps/web/src/company/desk-studio-model.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/web/src/company/desk-studio-model.ts)، deskWidgets/validAssignedDesk؛ [apps/web/src/company/AssignedDesk.vue](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/web/src/company/AssignedDesk.vue). حفظ ذخیره/تخصیص ممکن است؛ renderer فعلی کارتابل واقعی نیست. |
| E05 | تعریف پارامتر، نسخه، منبع manual/tag، نمونهٔ دستی و تاریخچه موجود است. valueType فعلی چهار نوع number/integer/string/boolean و subjectKind فعلی company/site/area/resource است. | [apps/api/src/operations/data-parameters.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/operations/data-parameters.ts)، normalize/scope/manual/history؛ جداول data_parameters، data_parameter_revisions و data_manual_samples. رکورد چندفیلدی و فایل را نباید یک پارامتر فرض کرد. |
| E06 | اتصال پارامتر به تولید اختصاصی است: processed_count و final_scrap_count؛ عدد صحیح، pcs، interval_delta و قرارداد بازهٔ یک‌دقیقه‌ای را کنترل می‌کند. | [apps/api/src/operations/production/parameter-inputs.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/operations/production/parameter-inputs.ts)، productionInputKeys/countParameterProblem/resolveParameterCount. این مصرف‌کننده نمونهٔ معتبر حفظ منشأ است، نه API عمومی همهٔ Workflowها. |
| E07 | ورودی سفارشی منبع تعریف می‌شود، اما consumer آن resource است؛ قالب‌های آمادهٔ تولید هم وجود دارند. | [apps/api/src/telemetry/input-definitions.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/telemetry/input-definitions.ts)، saveInputDefinition؛ [apps/web/src/company/resource-inputs.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/web/src/company/resource-inputs.ts). متن خود تعریف می‌گوید مصرف خودکار عمومی پیاده نشده؛ ذخیرهٔ mapping با اجرای مصرف‌کننده یکی نیست. |
| E08 | مسیرهای خواندن history/aggregate تگ و ورودی HTTP، فایل و pull وجود دارند. آداپتور data-hub/adapters.ts نگاشت time/count دارد. | [apps/api/src/telemetry/http.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/telemetry/http.ts)؛ [apps/api/src/data-hub/http.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/data-hub/http.ts)؛ [apps/api/src/data-hub/adapters.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/data-hub/adapters.ts). ورود فایل شمارش، واردکنندهٔ عمومی برنامه یا جدول نیست. |
| E09 | جدول telemetry_commands و مسیر commands موجود است، ولی command فقط get_status/pause_collection/resume_collection را می‌پذیرد. | [apps/api/src/telemetry/management.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/src/telemetry/management.ts)، command؛ [apps/api/migrations/postgres/001-tenant.sql](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/api/migrations/postgres/001-tenant.sql). پیشوند TAG.OUT یا این صف، اثبات نوشتن عمومی روی تجهیزات نیست. |
| E10 | companyShiftRange بازهٔ شیفت و تعطیلی/عبور از نیمه‌شب را محاسبه می‌کند. compileDataExpression زبان محدود حسابی با یک متغیر x است. | [apps/web/src/company/shift-range.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/web/src/company/shift-range.ts)؛ [apps/web/src/company/data-expression.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/web/src/company/data-expression.ts). اولی دفتر برنامهٔ افراد نیست؛ دومی موتور شاخص چندورودی یا قواعد عمومی نیست. |
| E11 | Release/Case/Inbox بررسی‌شده در WorkflowWorkspace از localStorage تغذیه می‌شوند. مدل‌ساز و شبیه‌سازی حاضرند؛ ذخیرهٔ جدید روی فایل و نمای هر BPMNPlane تغییر محلی است. | [apps/web/src/workflow/WorkflowWorkspace.vue](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/apps/web/src/workflow/WorkflowWorkspace.vue)، loadState/startCase/publish؛ WorkflowStudio.vue و diagram-view.ts/file-reference.ts در manifest. فایل ذخیره‌شده، انتشار اجرایی نیست. |
| E12 | ابزار نصب/کنترل Operaton با DB مجزا در برنچ توسعه وجود دارد؛ package.json شامل bpmn-js و token-simulation است و form-js/dmn-js در dependencies این نسخه نیست. | [tools/control/README.md](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/tools/control/README.md)؛ [package.json](https://github.com/hossein-aghaie/sfp24-platform/blob/75b46883c9ff4f3101dde62fae261dfacabf4720/package.json). روشن‌بودن موتور، نسخهٔ پاسخ‌دهنده و اجرای واقعی در این بررسی تست نشد. |

## چیزی که در محدودهٔ جست‌وجو پیدا نشد

در `apps/api/src`، `services/workflow/src`، `packages/contracts` و Migrationهای PostgreSQL، اتصال عملیاتی ایجاد/Claim/Complete وظیفهٔ Operaton، رجیستری عمومی فرم/انتشار/برنامه و مدل عمومی گروه و مسئولیت زمان‌مند مشاهده نشد. پوشهٔ services/workflow/src در این checkout فایل اجرایی نداشت. نتیجهٔ جست‌وجوی workflow/operaton در API عمدتاً پیام وضعیت پیکربندی و توضیح گذار دسترسی بود.

این، ادعای «هیچ قابلیت مشابهی در هیچ شاخه یا محیطی وجود ندارد» نیست. پیش از تغییر، مسیر مالک هر قابلیت دوباره بررسی شود. مبنای Spec، توسعهٔ عمومیِ مورد نیاز است، نه حذف عجولانهٔ کدهای فعلی.

## BPMN مرجع فعلی

- مسیر محلی: `workflows/templates/maintenance-pilot/Factory_Maintenance.bpmn`.
- SHA-256: `eb5f4bba399530a0be577983ea24333fc73331fabd9008bcf6f4ae164894c0cc`.
- این نسخه در زمان بررسی **untracked** است؛ لینک ساختگی به blob آن در HEAD داده نشده است.
- یک process اصلی، زیرفرایندهای داخل همان فایل و هفت BPMNPlane دارد. برچسب نمای کلی، رسیدگی، برنامه و شاخص‌ها صرفاً دادهٔ نمونه‌اند.
- process اصلی `isExecutable="false"` دارد؛ وجود فرم در documentation یا عنوان بلوک، اتصال اجرایی ایجاد نمی‌کند. روشن‌کردن یک پرچم به‌تنهایی آن را آمادهٔ اجرا نمی‌کند.
- پنج فایل قدیمی حذف‌شده از GitHub بازگردانده نشده‌اند. مدل فعلی نیز در این مأموریت تغییر یا دوباره منتشر نشده است.
- شروع‌های مستقلِ شاخه‌های نمای کلی باید پیش از انتشار اجرایی بررسی شوند؛ اجرای این پرونده لزوماً یک اجرای واحد برای همهٔ شاخه‌های دوره‌ای/درخواستی نیست. Spec اجازه می‌دهد یک بستهٔ راهکار چند تعریف فرایند مرتبط داشته باشد، بدون الزام به فایل‌های جدا برای کاربر.

## آزمون واقعاً اجراشده در این بررسی

دستور زیر روی کد محلی اجرا شد؛ آزمون‌های انتخاب‌شده واحد و مبتنی بر fixture/mock هستند، نه آزمایش اتصال زندهٔ موتور یا ماشین:

```powershell
pnpm exec tsx --no-cache --test test/company-shift.test.ts test/desk-studio.test.ts test/definition-catalog.test.ts test/production-parameter-inputs.test.ts test/data-expression.test.ts
```

نتیجه: **۱۸ آزمون، ۱۸ موفق، صفر شکست و صفر skipped**. موارد شامل مرز شیفت، اعتبار تعریف میز، قواعد محدود expression، منشأ نمونه‌ها، شمارش ناقص/متعارض و نسخهٔ binding بودند. قبولی آن‌ها، قبولی ADR/Spec یا مسیر جدید Workflow نیست. در این مأموریت سرویس شروع، شرکت ساخته، دادهٔ عملیاتی نوشته یا Migration اجرا نشد.

## منابع فنی بیرونی؛ خوانده‌شده، نه تأیید سازگاری نصب محلی

- [User Task](https://docs.operaton.org/docs/documentation/reference/bpmn20/tasks/user-task/): وظیفه و انتساب فردی/گروهی.
- [External Tasks](https://docs.operaton.org/docs/documentation/user-guide/process-engine/external-tasks/): کار قابل دریافت و تکمیل توسط Worker.
- [Process Versioning](https://docs.operaton.org/docs/documentation/user-guide/process-engine/process-versioning/): اجرای باز به نسخهٔ خود متصل می‌ماند.
- [Multi-Tenancy](https://docs.operaton.org/docs/documentation/user-guide/process-engine/multi-tenancy/): tenantId به‌تنهایی جای کنترل دسترسی همهٔ APIها را نمی‌گیرد.
- [Task Forms](https://docs.operaton.org/docs/documentation/user-guide/task-forms/): ارجاع فرم و امکان نمایش توسط برنامهٔ اختصاصی.
- [form-js](https://bpmn.io/toolkit/form-js/): طراح/نمایشگر فرم JSON؛ جایگزین سرویس داده و مجوز نیست.

مستندات وب ممکن است از نسخهٔ نصب‌شده جلوتر باشند. انتخاب نسخهٔ کتابخانه، نام extensionهای BPMN و قابلیت REST باید در S0 روی نسخهٔ دقیق موتور آزمایش شود. از تشابه نام یا پسوند .form، سازگاری خودکار استنباط نشده است.

</div>
