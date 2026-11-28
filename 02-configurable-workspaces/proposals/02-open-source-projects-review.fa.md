# SFP24 — بررسی نمونه‌های متن‌باز در پاسخ به چالش محیط‌های کاری قابل پیکربندی

**شماره سند:** ۰۲  
**نوع سند:** پژوهش تطبیقی نمونه‌های Open Source، نه راهکار پیشنهادی مستقل، نه انتخاب معماری و نه مجوز پیاده‌سازی  
**تاریخ:** ۲۰۲۶-۱۱-۲۸  
**نسخه مبنای چالش:** ۰٫۴ — [صورت مسئله مشترک](../00-challenge.fa.md)  
**ارتباط:** [پاسخ پیشنهادی شماره ۱](01-proposed-solution.fa.md) | [مراجع مشترک پژوهش](../references.fa.md)

این سند گزارش دور بررسی مخازن GitHub پس از تدوین پاسخ پیشنهادی شماره ۱ است. هدف، شناسایی سازوکارهایی است که از نظر ماهیت به چالش SFP24 نزدیک هستند، نه یافتن پروژه‌هایی که صرفاً نام یا کلیدواژه مشابه دارند. یافته‌ها می‌توانند برای نقد، تکمیل و اعتبارسنجی پاسخ‌های آینده استفاده شوند؛ این سند خود یک پاسخ معماری جدید نیست. تصاویر زیر از مخازن و README خود پروژه‌ها ارجاع شده‌اند و نمودارها بازنمایی تحلیلی مفاهیم هستند، نه دیاگرام رسمی یا شاهد مستقل بر اجرای قابلیت‌ها.

## فهرست مطالب

- [۱. معیار شناسایی پروژه‌های واقعاً مشابه SFP24](#section-1)
- [۲. پروژه ISPF — یکپارچگی صنعتی](#section-2)
- [۳. پروژه Corteza — معماری فرم و Workspace](#section-3)
- [۴. پروژه‌های چینی — اتصال فرم، سازمان و BPMN](#section-4)
- [۵. پروژه NocoBase — ترکیب عملیات مستقل و Workflow](#section-5)
- [۶. پروژه‌های تخصصی ترکیب BPMN، فرم و کارتابل](#section-6)
- [۷. ThingsBoard — Data Binding و داشبورد عملیاتی](#section-7)
- [۸. پروژه‌های مکمل صنعتی و عمومی](#section-8)
- [۹. مقایسه ماهوی پروژه‌های اصلی](#section-9)
- [۱۰. اولویت بررسی عمیق سورس و نتیجه تحقیق](#section-10)

<a name="section-1"></a>

## ۱. معیار شناسایی پروژه‌های واقعاً مشابه SFP24

سند چالش و پاسخ پیشنهادی شماره ۱ مجدداً از مخزن اسناد خوانده شدند. معیار انتخاب پروژه‌ها بر اساس ماهیت مسئله قرار گرفت، نه وجود کلماتی مانند BPMN، MES، Workflow یا Low-code در توضیحات GitHub.

پروژه‌ای برای ما اهمیت دارد که دست‌کم بخشی از این مسائل را واقعاً حل کرده باشد:

| محور | معیار بررسی |
|---|---|
| هسته عمومی | تعریف فعالیت‌های مختلف شرکت بدون تغییر سورس هسته |
| Form Definition | ساخت، ذخیره و اجرای فرم‌های پویا |
| Workspace | طراحی محیط کاری متناسب با مسئولیت افراد |
| Component Registry | استفاده مجدد از اجزای عملیاتی |
| Binding | اتصال داده، فرم، رخداد، زمینه و عملیات |
| Workflow | اجرای واقعی فرایند و مدیریت وظایف انسانی |
| استقلال عملیات | امکان ثبت و انجام کار بدون اجبار به Workflow |
| اتوماسیون صنعتی | اتصال تجهیزات، هشدار، داده زنده و عملیات انسانی |
| سادگی | قابلیت پیکربندی توسط مدیر شرکت، نه فقط توسعه‌دهنده |

نتایج اولیه نشان می‌دهند که نباید تحقیقات را فقط در خانواده موتورهای BPMN ادامه دهیم. برخی پروژه‌های متن‌باز در زمینه مدل‌سازی عمومی اطلاعات و محیط‌های کاری، و برخی در زمینه ارتباط تجهیزات، رخدادها و عملیات انسانی، شباهت ماهوی بیشتری به قسمت‌هایی از SFP24 دارند.

<a name="section-2"></a>

## ۲. مهم‌ترین کشف تحقیق: پروژه ISPF

**Industrial Solutions Platform — ISPF**  
Java / React — AGPL-3.0 — مخزن ایجادشده در ژوئیه ۲۰۲۶؛ مجوز بخش‌های مختلف، از جمله Driverها، ممکن است متفاوت باشد.

[مخزن GitHub](https://github.com/iot-solutions-ru/ispf) · [مستندات معماری](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/architecture.md)

![محیط اپراتور ISPF — تصویر مستندات خود پروژه](https://raw.githubusercontent.com/iot-solutions-ru/ispf/main/docs/assets/ispf-operator-apps.png)

از میان پروژه‌هایی که در این دور بررسی شدند، این پروژه بیشترین شباهت مفهومی را به ترکیب صنعتی موردنظر SFP24 دارد؛ نه صرفاً به یکی از اجزای آن.

ایده اصلی ISPF این است که تجهیزات، متغیرها، توابع، رخدادها، داشبوردها، قواعد هشدار و Workflow از طریق یک مدل عمومی با یکدیگر ارتباط داشته باشند. راهکارهای صنعتی نیز به‌صورت بسته‌های تعریفی قابل نصب باشند، بدون اینکه برای هر صنعت سورس هسته تغییر کند.

[مدل اشیا](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/object-model.md) · [بسته‌های برنامه](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/applications.md) · [محیط‌های اپراتوری](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/operator-apps.md)

### بررسی مستقیم سورس

این موارد در خود مخزن شناسایی شدند؛ وجود فایل به‌تنهایی اثبات کیفیت یا تکمیل قابلیت نیست. بخش‌هایی از منطق Work Queue، Event Trigger، فرم و بسته OEE مستقیماً خوانده شدند.

| فایل یا مسیر واقعی | مسئولیت |
|---|---|
| [WorkflowEngine.java](https://github.com/iot-solutions-ru/ispf/blob/main/packages/ispf-plugin-workflow/src/main/java/com/ispf/plugin/workflow/WorkflowEngine.java) | موتور اجرای فرایند |
| [BpmnParser.java](https://github.com/iot-solutions-ru/ispf/blob/main/packages/ispf-plugin-workflow/src/main/java/com/ispf/plugin/workflow/BpmnParser.java) | تحلیل تعریف BPMN |
| [WorkQueueService.java](https://github.com/iot-solutions-ru/ispf/blob/main/packages/ispf-server-workflow/src/main/java/com/ispf/server/workflow/WorkQueueService.java) | دریافت، پذیرش و تکمیل وظایف |
| [WorkflowEventTriggerListener.java](https://github.com/iot-solutions-ru/ispf/blob/main/packages/ispf-server-workflow/src/main/java/com/ispf/server/workflow/WorkflowEventTriggerListener.java) | اتصال رخدادهای سیستم به Workflow |
| [WorkflowDueTimerScheduler.java](https://github.com/iot-solutions-ru/ispf/blob/main/packages/ispf-server-workflow/src/main/java/com/ispf/server/workflow/WorkflowDueTimerScheduler.java) | پردازش زمان‌بندی فرایند |
| [ManifestActionForm.tsx](https://github.com/iot-solutions-ru/ispf/blob/main/apps/web-console/src/components/operator/ManifestActionForm.tsx) | ساخت فرم عملیاتی براساس تعریف |
| [BindingRulesPanel.tsx](https://github.com/iot-solutions-ru/ispf/blob/main/apps/web-console/src/components/binding/BindingRulesPanel.tsx) | تنظیم قواعد Binding |
| [WorkQueuePanel.tsx](https://github.com/iot-solutions-ru/ispf/blob/main/apps/web-console/src/components/operator/WorkQueuePanel.tsx) | نمایش کارتابل عملیاتی |
| [AlarmBarOverlay.tsx](https://github.com/iot-solutions-ru/ispf/blob/main/apps/web-console/src/components/operator/AlarmBarOverlay.tsx) | نمایش هشدار در محیط اپراتوری |
| [examples/mes-oee-reference/bundle.json](https://github.com/iot-solutions-ru/ispf/blob/main/examples/mes-oee-reference/bundle.json) | نمونه تعریف عملیاتی OEE |

در WorkflowEventTriggerListener.java واقعاً یک Listener وجود دارد که رخداد شیء از نوع EVENT_FIRED را دریافت کرده و سرویس Workflow را فراخوانی می‌کند.

در WorkQueueService.java نیز عملیات Claim و Complete، بررسی وضعیت وظیفه، مسئول آن، قفل‌گذاری رکورد و فراخوانی سرویس اجرای Workflow مشاهده می‌شود. این مشاهده به معنای ممیزی کامل مجوزها یا تضمین هم‌زمانی در کل سامانه نیست.

در ManifestActionForm.tsx، فهرست گزینه‌های یک فیلد می‌تواند از یک تابع مشخص Backend دریافت شود و داده یک رکورد انتخاب‌شده به فرم منتقل شود. این همان نوع Context Binding است که در سند SFP24 درباره آن صحبت شد.

![مدل‌ساز BPMN در ISPF — تصویر مستندات پروژه](https://raw.githubusercontent.com/iot-solutions-ru/ispf/main/docs/assets/ispf-bpmn-workflow.png)

### شباهت با سناریوی صنعتی ما

~~~mermaid
flowchart TD
    A["تجهیزات و داده‌های عملیاتی"] --> B["مدل عمومی اشیا و متغیرها"]
    B --> C["قواعد، رخدادها و توابع"]
    C --> D["BPMN Workflow"]
    C --> E["هشدار و محاسبات"]
    D --> F["محیط اپراتور، فرم، کارتابل و داشبورد"]
    E --> F
~~~

*بازنمایی مفهومی ارتباط قابلیت‌های ISPF براساس مستندات و بخش‌های بررسی‌شده سورس؛ نه دیاگرام رسمی پروژه.*

خود پروژه یک نمونه مستقل برای OEE دارد:

- تعریف شیفت و خط تولید؛
- زمان برنامه‌ریزی‌شده و توقف؛
- تعداد کل و تعداد سالم؛
- محاسبه Availability، Performance و Quality؛
- ثبت توقف توسط اپراتور؛
- محاسبه مجدد KPI و نمایش نتیجه در داشبورد.

در فایل واقعی bundle.json، توابع mes_oee_listShifts، mes_oee_getKpi و mes_oee_addDowntime همراه با تعریف داشبورد، مهاجرت داده و محیط اپراتور وجود دارند.

[نمونه واقعی بسته OEE](https://github.com/iot-solutions-ru/ispf/blob/main/examples/mes-oee-reference/bundle.json) · [راهنمای سناریوی OEE](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/reference-mes-oee-walkthrough.md)

در مستند نمونه، محاسبه OEE با SQL تعریف می‌شود. این مثال شواهدی از کنار هم قرار گرفتن تعریف داده، تابع، KPI و رابط اپراتوری است؛ به‌تنهایی اثبات تشخیص همه توقف‌های واقعی، تخصیص علت به اپراتور در پایان شیفت، یا پشتیبانی از تمام سناریوهای چالش SFP24 نیست.

### محدودیت‌های مهم ISPF

- پروژه بسیار جدید است.
- موتور BPMN اختصاصی آن طبق مستندات در وضعیت Beta قرار دارد.
- تمام سازه‌های BPMN، از جمله Multi-instance، Inclusive Gateway، Event-based Gateway، Compensation و DMN را پشتیبانی نمی‌کند.
- نمونه OEE از SQL و بسته‌های تعریفی استفاده می‌کند؛ سادگی پیکربندی توسط مدیر غیرمتخصص هنوز اثبات نشده است.
- مجوز AGPL-3.0 برای استفاده مستقیم از کد در محصول تجاری نیازمند بررسی حقوقی است؛ تجاری بودن به‌خودی‌خود با AGPL ممنوع نیست.
- خود پروژه محدودیت‌ها و آزمون‌های میدانی تکمیل‌نشده را مستند کرده است.

[مستندات BPMN](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/workflows.md) · [محدودیت‌های اعلام‌شده پروژه](https://github.com/iot-solutions-ru/ispf/blob/main/docs/en/known-limitations.md) · [مجوز](https://github.com/iot-solutions-ru/ispf/blob/main/LICENSE)

**ارزش ISPF برای ما فعلاً مطالعه معماری یکپارچه صنعتی است، نه جایگزین‌کردن هسته SFP24.**

<a name="section-3"></a>

## ۳. پروژه Corteza — نزدیک به معماری پیشنهادی فرم و Workspace

**[cortezaproject/corteza](https://github.com/cortezaproject/corteza)**

Go / Vue / TypeScript — Apache 2.0

Corteza از جهت عمومی‌سازی ساختار اطلاعات و محیط کاری، یکی از مهم‌ترین پروژه‌های این تحقیق است. موتور Automation آن در این بررسی به‌عنوان موتور BPMN استاندارد احراز نشده است، اما این موضوع ارزش مطالعه آن را کم نمی‌کند.

در سورس Backend، ساختارهای مستقلی برای موارد زیر وجود دارند:

| فایل واقعی | تعریف |
|---|---|
| [module.go](https://github.com/cortezaproject/corteza/blob/2026.9.x/server/compose/types/module.go) | مدل اطلاعات |
| [module_field.go](https://github.com/cortezaproject/corteza/blob/2026.9.x/server/compose/types/module_field.go) | فیلدهای قابل تعریف |
| [record.go](https://github.com/cortezaproject/corteza/blob/2026.9.x/server/compose/types/record.go) | رکورد اطلاعات |
| [page.go](https://github.com/cortezaproject/corteza/blob/2026.9.x/server/compose/types/page.go) | تعریف صفحه و کامپوننت‌ها |
| [page_layout.go](https://github.com/cortezaproject/corteza/blob/2026.9.x/server/compose/types/page_layout.go) | چیدمان مستقل صفحه |
| [chart.go](https://github.com/cortezaproject/corteza/blob/2026.9.x/server/compose/types/chart.go) | تعریف نمودار |
| [server/automation/](https://github.com/cortezaproject/corteza/tree/2026.9.x/server/automation) | زیرساخت اجرای Automation |

این تفکیک به چیزی که برای SFP24 پیشنهاد کردیم بسیار نزدیک است.

در فایل واقعی page_layout.go، ساختار PageLayoutBlock شامل شناسه کامپوننت و موقعیت و ابعاد آن است. در همان فایل، تنظیمات دیگری برای نمایش شرطی، نقش‌ها، اعتبارسنجی فیلدها و عملیات صفحه وجود دارد.

در page.go نیز هر PageBlock دارای نوع، تنظیمات، شناسه و ویژگی‌های چیدمان است.

Corteza امکان قرار دادن جدول رکوردها، فرم، تقویم، نمودار و دکمه اجرای Workflow را در صفحات قابل پیکربندی ارائه می‌کند. برای جزئیات اجرایی و نسخه امکانات باید مستندات و سورس Compose بررسی شوند: [مستندات Corteza](https://docs.cortezaproject.org/) · [سورس رابط Compose](https://github.com/cortezaproject/corteza/tree/2026.9.x/client/web/compose).

**ارزش برای SFP24:** مطالعه نحوه تفکیک Data Definition، Component، Page Definition، Layout و Action؛ همچنین بررسی امکان استفاده مجدد از بخش‌هایی از معماری و کد با توجه به مجوز Apache 2.0.

<a name="section-4"></a>

## ۴. پروژه‌های چینی — اتصال واقعی فرم، سازمان و BPMN

### Yudao / RuoYi-Vue-Pro

**[YunaiV/ruoyi-vue-pro](https://github.com/YunaiV/ruoyi-vue-pro)**

Java / Spring Boot / Vue / Flowable — MIT

این پروژه صرفاً یک BPMN Editor نیست. زیرساخت مدیریت کاربران، سازمان، مجوز داده، Multi-tenancy، فرم‌ها، Workflow و مجموعه‌ای از قابلیت‌های تجاری و صنعتی را در یک پلتفرم توسعه داده است.

![طراح BPMN — تصویر مخزن Yudao](https://raw.githubusercontent.com/YunaiV/ruoyi-vue-pro/master/.image/%E5%B7%A5%E4%BD%9C%E6%B5%81%E8%AE%BE%E8%AE%A1%E5%99%A8-bpmn.jpg)

![طراح ساده فرایند — تصویر مخزن Yudao](https://raw.githubusercontent.com/YunaiV/ruoyi-vue-pro/master/.image/%E5%B7%A5%E4%BD%9C%E6%B5%81%E8%AE%BE%E8%AE%A1%E5%99%A8-simple.jpg)

در بررسی مستقیم سورس، بخش yudao-module-bpm اهمیت ویژه‌ای دارد.

یکی از مسائل مهم SFP24 این بود که Workflow چگونه بدون تعیین مستقیم نام افراد در نمودار، مسئول واقعی یک وظیفه را از هسته پیدا کند.

در این پروژه کلاس [BpmTaskCandidateInvoker.java](https://github.com/YunaiV/ruoyi-vue-pro/blob/master/yudao-module-bpm/src/main/java/cn/iocoder/yudao/module/bpm/framework/flowable/core/candidate/BpmTaskCandidateInvoker.java) وجود دارد.

وظایف واقعی این کلاس شامل دریافت راهبرد تخصیص از تعریف BPMN، محاسبه افراد واجد شرایط، اجرای محاسبه در زمینه Tenant، حذف کاربران غیرفعال و اعمال راهبرد جایگزین در صورت خالی بودن فهرست مسئولان است.

این سازوکار به مسئله تخصیص وظیفه بر اساس اطلاعات هسته در SFP24 ارتباط مستقیم دارد؛ هرچند پشتیبانی از تقویم حضور و آماده‌باش موردنظر ما در این بررسی تأیید نشده است.

همچنین در [BpmFormDO.java](https://github.com/YunaiV/ruoyi-vue-pro/blob/master/yudao-module-bpm/src/main/java/cn/iocoder/yudao/module/bpm/dal/dataobject/definition/BpmFormDO.java) تعریف فرم به‌عنوان یک موجودیت مستقل در دیتابیس، شامل شناسه، نام، وضعیت، تنظیمات و آرایه فیلدها ذخیره می‌شود.

[سورس کامل ماژول BPM](https://github.com/YunaiV/ruoyi-vue-pro/tree/master/yudao-module-bpm) · [راهبردهای تخصیص وظیفه](https://github.com/YunaiV/ruoyi-vue-pro/tree/master/yudao-module-bpm/src/main/java/cn/iocoder/yudao/module/bpm/framework/flowable/core/candidate/strategy)

### RuoYi-Flowable-Plus

**[KonBAI-Q/RuoYi-Flowable-Plus](https://github.com/KonBAI-Q/RuoYi-Flowable-Plus)**

Vue / Flowable / Java — MIT طبق معرفی پروژه؛ نیازمند بازبینی مجوز در نسخه مورد استفاده.

نمونه دیگری از ترکیب فرم‌ساز تحت وب، مدل‌ساز BPMN و زیرساخت مدیریت سازمان است. ارزش آن برای ما مقایسه روش ساده‌تر ارائه BPMN به مدیر شرکت است. در این دور مطالعه عمیق کد تخصیص و Runtime این پروژه انجام نشد.

### Lowflow Design

**[tsai996/lowflow-design](https://github.com/tsai996/lowflow-design)**

Vue 3 / TypeScript — MIT

این پروژه از نظر تجربه پیکربندی اهمیت ویژه‌ای دارد. به‌جای اینکه مدیر حتماً درگیر تمام جزئیات BPMN شود، یک طراح بصری ساده‌تر برای فرایندهای تأیید ارائه می‌کند و می‌تواند از تعریف ساختاریافته خود BPMN XML تولید کند.

![طراح گردش کار — تصویر README پروژه Lowflow](https://raw.githubusercontent.com/tsai996/lowflow-design/main/public/flow.png)

![پنل تنظیم گره — تصویر README پروژه Lowflow](https://raw.githubusercontent.com/tsai996/lowflow-design/main/public/penal.png)

قابلیت‌های مستند آن شامل تعیین مسئول براساس نقش، مدیر سازمان یا فیلد فرم، تأیید ترتیبی، تأیید جمعی، تعیین درصد لازم برای تأیید، بازگشت، انتقال و تفویض وظیفه است. [راهنمای پروژه](https://github.com/tsai996/lowflow-design/blob/main/README.md) · [سورس طراح فرایند](https://github.com/tsai996/lowflow-design/tree/main/src/views/flowDesign)

اما خود این مخزن عمدتاً Designer است؛ موتور اجرایی کامل محسوب نمی‌شود. نمایش تنظیمات در Designer به‌تنهایی تضمین اجرای آن‌ها در موتور نیست.

**نکته قابل استخراج:** شاید برای سناریوهای ساده، در کنار BPMN Editor استاندارد بتوانیم یک سطح پیکربندی ساده‌تر داشته باشیم که مدیر شرکت بدون شناخت تمام مفاهیم BPMN فرایندهای متداول را تعریف کند. این هنوز پیشنهاد تحقیقاتی است.

<a name="section-5"></a>

## ۵. پروژه NocoBase — ترکیب عملیات مستقل و Workflow

**[nocobase/nocobase](https://github.com/nocobase/nocobase)**

Node.js / TypeScript / React — مجوزهای متفاوت در بخش‌های مختلف

NocoBase از جهت هدف عمومی‌سازی نرم‌افزار اهمیت زیادی دارد.

در این سیستم می‌توان مجموعه اطلاعات تعریف کرد، فرم ساخت، جدول و نمودار ایجاد کرد، صفحات را چید و عملیات را به رخدادهای داده یا Workflow متصل کرد.

نکته‌ای که برای ما مهم است این است که ثبت یک رکورد الزاماً به معنی شروع Workflow نیست.

در صورت نیاز، فرایند می‌تواند هنگام ایجاد یا تغییر رکورد، در یک زمان مشخص یا بر اثر عملیات کاربر آغاز شود.

همچنین Manual Node می‌تواند اجرای فرایند را متوقف کند، وظیفه‌ای برای فرد ایجاد کند و پس از دریافت نتیجه ادامه پیدا کند. فهرست وظایف نیز به‌صورت یک Block در صفحه قابل استفاده است. [مستندات NocoBase](https://docs.nocobase.com/)

در سورس GitHub، وجود پلاگین مستقل زیر بررسی شد:

[plugin-workflow-manual](https://github.com/nocobase/nocobase/tree/main/packages/plugins/%40nocobase/plugin-workflow-manual)

این پلاگین در شاخه بررسی‌شده دارای [مجوز Apache 2.0](https://github.com/nocobase/nocobase/blob/main/packages/plugins/%40nocobase/plugin-workflow-manual/LICENSE) است.

**محدودیت مهم:** همه قابلیت‌های NocoBase متن‌باز نیستند. طبق مستندات پروژه، پلاگین Approval پیشرفته در مجموعه پلاگین‌های غیرمتن‌باز قرار دارد. بنابراین نباید تمام قابلیت‌های محصول تجاری را قابل استخراج از GitHub تصور کنیم. نسخه و شرایط مجوز هر قابلیت باید جداگانه بررسی شود.

<a name="section-6"></a>

## ۶. پروژه‌های تخصصی ترکیب BPMN، فرم و کارتابل

### Spiff Arena

**[sartography/spiff-arena](https://github.com/sartography/spiff-arena)**

موتور Python، محیط طراحی BPMN، فرم مبتنی بر JSON Schema و UI Schema، اجرای فرایند، وظایف انسانی و کنترل دسترسی.

برای بررسی مدل مستقل فرم، اتصال آن به User Task و اجرای فرایند ارزشمند است.

![فرم‌ساز Spiff Arena — تصویر مستندات پروژه](https://raw.githubusercontent.com/sartography/spiff-arena/main/docs/images/Form-Builder.png)

[سورس Backend](https://github.com/sartography/spiff-arena/tree/main/spiffworkflow-backend) · [مستندات مخزن](https://github.com/sartography/spiff-arena/tree/main/docs) · [مجوز](https://github.com/sartography/spiff-arena/blob/main/LICENSE)

### Formsflow

**[AOT-Technologies/forms-flow-ai](https://github.com/AOT-Technologies/forms-flow-ai)**

ترکیب Form.io، Camunda 7، Keycloak، API و Redash. پروژه‌ای مهم برای بررسی اتصال چند زیرساخت مستقل به یک تجربه کاربری واحد. در عین حال، وابستگی به چندین سرویس، هزینه استقرار و نگهداری را به موضوعی جدی تبدیل می‌کند.

![طراحی فرم — تصویر مخزن Formsflow](https://raw.githubusercontent.com/AOT-Technologies/forms-flow-ai/develop/.images/Designer_form-edit.png)

![طراحی Workflow — تصویر مخزن Formsflow](https://raw.githubusercontent.com/AOT-Technologies/forms-flow-ai/develop/.images/designer-workflow.PNG)

[مستند وابستگی‌ها و نسخه اجزا](https://github.com/AOT-Technologies/forms-flow-ai/blob/develop/DEPENDENCIES.md) · [ماژول BPM](https://github.com/AOT-Technologies/forms-flow-ai/tree/develop/forms-flow-bpm) · [رابط کاربری](https://github.com/AOT-Technologies/forms-flow-ai/tree/develop/forms-flow-web)

### m8flow

**[AOT-Technologies/m8flow](https://github.com/AOT-Technologies/m8flow)**

Python / Apache 2.0. پروژه جدیدتری با تعریف Tenant، BPMN، فرم JSON Schema، نسخه‌بندی، Task Inbox و Connectorهای مستقل.

ساختار Backend آن شامل دایرکتوری‌های مجزا برای Workflow، Identity، Authorization، Scheduler و Connectors است. قابلیت اتصال فرم و UI Schema به User Task، چرخه انتشار مدل، تخصیص براساس Lane و زمان‌بند پس‌زمینه در README شرح داده شده‌اند. وجود دایرکتوری‌ها به‌تنهایی اثبات صحت همه این سازوکارها نیست.

![معماری m8flow — نمودار رسمی مخزن پروژه](https://raw.githubusercontent.com/AOT-Technologies/m8flow/main/docs/images/architecture.svg)

[README و قابلیت‌ها](https://github.com/AOT-Technologies/m8flow/blob/main/README.md) · [تور محصول و تصاویر](https://github.com/AOT-Technologies/m8flow/blob/main/docs/tour.md) · [سورس Backend](https://github.com/AOT-Technologies/m8flow/tree/main/m8flow-backend/src/m8flow_backend)

### Imixs Forms

**[imixs/imixs-forms](https://github.com/imixs/imixs-forms)**

رویکرد متفاوتی دارد: فرم و عملیات می‌توانند در تعریف BPMN قرار بگیرند و مستقیماً از آن تولید شوند.

برای مقایسه مزایا و معایب Form Definition مستقل در برابر فرم وابسته به BPMN اهمیت دارد.

![نمونه فرم Imixs — تصویر خود مخزن](https://raw.githubusercontent.com/imixs/imixs-forms/main/imixs-forms-001.png)

[راهنمای پروژه](https://github.com/imixs/imixs-forms/blob/main/README.md) · [نمونه‌های BPMN](https://github.com/imixs/imixs-forms/tree/main/bpmn)

<a name="section-7"></a>

## ۷. ThingsBoard — الگوی مهم برای Data Binding و داشبورد عملیاتی

**[thingsboard/thingsboard](https://github.com/thingsboard/thingsboard)**

ThingsBoard را به دلیل IoT بودن انتخاب نکردیم؛ بلکه مدل طراحی Dashboard و اتصال اجزا در آن، برای SFP24 اهمیت دارد.

![نمای SCADA — تصویر معرفی رسمی ThingsBoard](https://github.com/user-attachments/assets/6f2a6dd2-7b33-4d17-8b92-d1f995adda2c)

![پردازش و واکنش به داده — تصویر معرفی رسمی ThingsBoard](https://github.com/user-attachments/assets/c23dcc9b-aeba-40ef-9973-49b953fc1257)

در سورس آن دو فایل مستقیماً بررسی شدند:

- [dashboard.models.ts](https://github.com/thingsboard/thingsboard/blob/master/ui-ngx/src/app/shared/models/dashboard.models.ts)
- [widget.models.ts](https://github.com/thingsboard/thingsboard/blob/master/ui-ngx/src/app/shared/models/widget.models.ts)

تعاریف واقعی موجود در این فایل‌ها:

| ساختار | مسئولیت |
|---|---|
| WidgetTypeDescriptor | تعریف نوع و امکانات کامپوننت |
| WidgetTypeParameters | تنظیمات قابل استفاده برای کامپوننت |
| DashboardConfiguration | تعریف کامل داشبورد |
| DashboardLayout | چیدمان اجزا |
| DashboardState | وضعیت و زمینه فعلی داشبورد |
| Datasource | منبع اطلاعات |
| EntityAlias | ارجاع عمومی به دارایی یا تجهیز |
| WidgetActionSource | منشأ عملیات یک کامپوننت |

### قابلیت مهم: Entity Context

فرض کنیم یک جدول تجهیزات داریم. با انتخاب دستگاه شماره ۴، نمودارها، گیج‌ها و اطلاعات جزئی همان دستگاه نمایش داده شوند.

در ThingsBoard لازم نیست برای هر دستگاه یک داشبورد مستقل بسازیم. کامپوننت‌ها می‌توانند براساس Entity Alias و زمینه انتخاب‌شده در Dashboard اطلاعات خود را دریافت کنند.

[مستند Entity Aliases](https://thingsboard.io/docs/user-guide/entity-aliases/) · [مستند Widget Actions](https://thingsboard.io/docs/user-guide/ui/widget-actions/) · [سورس مدل Alias](https://github.com/thingsboard/thingsboard/blob/master/ui-ngx/src/app/shared/models/alias.models.ts)

این سازوکار مستقیماً برای سناریوی SFP24 قابل مطالعه است:

~~~mermaid
flowchart TD
    A["انتخاب تجهیز در نمای سه‌بعدی، جدول، کارتابل یا QR Code"] --> B["Shared Equipment Context / equipmentId"]
    B --> C["KPI"]
    B --> D["فرم"]
    B --> E["سوابق"]
    B --> F["هشدار"]
    B --> G["کارتابل"]
    B --> H["نمودار"]
~~~

*پیشنهاد تعمیم الگوی Context Binding به محیط سه‌بعدی SFP24؛ این نمودار ادعای وجود چنین ترکیبی در ThingsBoard نیست.*

**ارزش اصلی:** مطالعه و استخراج الگوی Component Registry، Context Binding، Action Binding، Layout و Drill-down.

ThingsBoard را به‌عنوان موتور عمومی مدیریت فرایندهای انسانی در نظر نمی‌گیریم. همچنین تصاویر و مستندات محصول ممکن است امکانات نسخه‌های مختلف را نشان دهند؛ مجوز و حضور هر قابلیت در سورس نسخه Community باید جداگانه بررسی شود.

<a name="section-8"></a>

## ۸. پروژه‌های مکمل صنعتی و عمومی

این پروژه‌ها از نظر پوشش کامل معماری SFP24 در اولویت اول نیستند، اما برای تکمیل شناخت نیازمندی‌ها ارزش دارند.

| پروژه | بخش قابل مطالعه |
|---|---|
| [Axelor Open Platform](https://github.com/axelor/axelor-open-platform) | مدل عمومی داده، View، Action و ساختار توسعه نرم‌افزار |
| [Axelor Studio](https://github.com/axelor/axelor-studio) | طراحی Low-code و اتصال BPM؛ مجوز استفاده مستقیم از این مخزن نیازمند بررسی جداگانه است |
| [Frappe](https://github.com/frappe/frappe) | DocType، فرم، Workspace، نقش، جدول، نمودار و گردش تأیید |
| [OpenRemote](https://github.com/openremote/core) | مدل عمومی دارایی، Agent، قواعد، داده و داشبورد |
| [FUXA](https://github.com/frangoteam/fuxa) | طراح بصری محیط صنعتی، HMI، اتصال PLC و داده زنده |
| [Mes-Open/OpenMes](https://github.com/Mes-Open/OpenMes) | OEE، توقفات، دستور کار، ارتباط ماشین و ایستگاه عملیاتی |
| [birdybro/OpenMES](https://github.com/birdybro/OpenMES) | محیط اپراتوری، بارکد، مستندات، ثبت رخداد تولید و ضایعات |
| [Operaton](https://github.com/operaton/operaton) | موتور BPMN، REST API، Tasklist و مدیریت اجرای فرایند |
| [Flowable](https://github.com/flowable/flowable-engine) | موتور اجرایی BPMN، CMMN و DMN |

در Frappe فایل [workspace.json](https://github.com/frappe/frappe/blob/develop/frappe/desk/doctype/workspace/workspace.json) نیز مستقیماً بررسی شد. تعریف Workspace در آن شامل نمودارها، نقش‌ها، لینک‌ها، فهرست‌های سریع، کارت‌های عددی و بلوک‌های سفارشی است.

OpenMES نیز برای استخراج نیازمندی‌های واقعی ایستگاه تولید و تفاوت توقف‌های برنامه‌ریزی‌شده و برنامه‌ریزی‌نشده ارزش تحقیقاتی دارد، حتی اگر معماری آن را برای هسته عمومی SFP24 انتخاب نکنیم. این پروژه‌های مکمل هنوز همگی در سطح کد اجرایی بررسی نشده‌اند؛ نام آن‌ها در این جدول به معنی تأیید تمام قابلیت‌ها یا مجوز استفاده نیست.

<a name="section-9"></a>

## ۹. مقایسه ماهوی پروژه‌های اصلی

این جدول ارزیابی کیفی براساس شواهد بررسی‌شده است؛ نه نتیجه Benchmark اجرایی.

**●** ارتباط مستقیم و مهم با موضوع تحقیق · **◐** ارتباط جزئی یا قابل تعمیم · **—** در این بررسی احراز نشده

| پروژه | فرم | Layout | Binding | BPMN | کارتابل | صنعت |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| ISPF | ● | ● | ● | ● | ● | ● |
| Corteza | ● | ● | ● | — | ◐ | — |
| Yudao | ● | ◐ | ◐ | ● | ● | ◐ |
| NocoBase | ● | ● | ● | — | ● | — |
| ThingsBoard | ◐ | ● | ● | — | — | ● |
| Spiff Arena | ● | ◐ | ● | ● | ● | — |
| Formsflow | ● | ◐ | ● | ● | ● | — |
| m8flow | ● | ◐ | ● | ● | ● | — |
| Frappe | ● | ● | ◐ | — | ◐ | ◐ |
| OpenMES | ◐ | ◐ | ◐ | — | ◐ | ● |

وجود علامت مثبت به معنی پوشش تمام نیازمندی‌های SFP24 در آن حوزه نیست. برای مثال، ISPF دارای فرم عملیاتی است، اما وجود Form Builder کامل و ساده برای مدیر غیرمتخصص هنوز تأیید نشده است.

<a name="section-10"></a>

## ۱۰. اولویت بررسی عمیق سورس و نتیجه تحقیق

به‌جای انتخاب یک پروژه و Fork کردن آن، پیشنهاد تحقیقاتی این است که مطالعه را بر اساس مسئله‌ای که هر پروژه بهتر حل کرده ادامه دهیم.

| اولویت مطالعه | پروژه | محور تحقیق |
|---|---|---|
| ۰۱ | ISPF | معماری یکپارچه صنعتی، رخداد، مدل عمومی اشیا، کارتابل و OEE |
| ۰۲ | Corteza + NocoBase | تعریف داده، فرم‌های عمومی، صفحات، Layout و عملیات مستقل |
| ۰۳ | ThingsBoard | Component Registry، Context، Data Binding و Action Binding |
| ۰۴ | Yudao + Lowflow Design | تخصیص پویا، انواع تأیید و ساده‌سازی تجربه طراحی فرایند |
| ۰۵ | Spiff Arena + m8flow + Formsflow | اتصال فرم به موتور BPMN، نسخه‌بندی و اجرای وظایف انسانی |
| ۰۶ | OpenMES + FUXA + OpenRemote | کشف سناریوهای واقعی صنعتی و الزامات محیط اپراتوری |

### نتیجه تحقیق

کشف مهم این دور از تحقیق این است که بخش قابل‌توجهی از مسائلی که در سند پاسخ پیشنهادی SFP24 تعریف شدند، قبلاً به روش‌های مختلف در پروژه‌های متن‌باز پیاده‌سازی شده‌اند. بنابراین ضرورت ندارد همه این سازوکارها را از صفر اختراع کنیم.

از طرف دیگر هنوز پروژه‌ای پیدا نشده است که بتوان با شواهد کافی تأیید کرد تمام ترکیب موردنظر ما، یعنی هسته عمومی، Data Hub، BPMN، فرم‌های مستقل، Workspace مسئولیت‌محور، محیط سه‌بعدی، KPI قابل تعریف و پیکربندی ساده توسط Company Admin را به‌صورت کامل و قابل اتکا فراهم کرده باشد.

**ISPF از نظر یکپارچگی صنعتی، Corteza از نظر ساختار عمومی محیط کاری و ThingsBoard از نظر اتصال اجزا، سه کشف مهم این مرحله هستند.**

### حدود اعتبار

بررسی در سطح سورس منتخب، ساختار مخازن، قراردادهای اطلاعاتی و مستندات انجام شده است. پروژه‌ها نصب و اجرا نشده‌اند، کیفیت و امنیت تمام کدها بررسی نشده و میزان سادگی کار با آن‌ها نیز هنوز اندازه‌گیری نشده است. مجوز هر بخش باید پیش از اقتباس مستقیم بررسی شود.

لینک‌های سورس به شاخه‌های بررسی‌شده اشاره می‌کنند و ممکن است در آینده تغییر کنند. برای تصمیم اجرایی یا اقتباس کد، نسخه دقیق، Commit SHA، تست و مجوز باید جداگانه ثبت شوند. تصاویر از مسیرهای شناسایی‌شده در مخازن و README رسمی پروژه‌ها ارجاع شده‌اند؛ محتوای تصویری و رندر نهایی Markdown در این مرحله مستقلاً آزموده نشده است.

در دور تحقیق هیچ تغییری در مخازن SFP24 انجام نشد؛ انتشار حاضر صرفاً ثبت مستندات تحقیق است. این نتایج به معنی انتخاب موتور، کتابخانه یا معماری نهایی نیستند.

[بازگشت به فهرست چالش و پاسخ‌ها](../README.md)
