# تحقیق بیرونی ۰۳ — مدل رابط و ترکیب اجزا

ادامه [تکامل مدل](06-external-schema-evolution.fa.md). محور RQ-06/07/15/21/23. سه نمونه با سازوکار متفاوت؛ هیچ انتخاب فناوری انجام نشده است.

## ۱. JSON Forms: مدل داده مستقل از مدل ارائه

[coreReducer](https://github.com/eclipsesource/jsonforms/blob/fe789f416c47c7e6685fcec93cea333ba9b7725e/packages/core/src/reducers/core.ts#L122-L260) schema، uischema و data را جدا نگه می‌دارد؛ AJV هنگام INIT، تغییر schema و تغییر data اعتبارسنجی می‌کند. تغییر UI Schema لزوماً تغییر مدل داده نیست. [findUiControl/composeWithUi](https://github.com/eclipsesource/jsonforms/blob/fe789f416c47c7e6685fcec93cea333ba9b7725e/packages/core/src/util/uischema.ts#L56-L110) درخت layout و مسیر control را به داده مرتبط می‌کند. [runtime](https://github.com/eclipsesource/jsonforms/blob/fe789f416c47c7e6685fcec93cea333ba9b7725e/packages/core/src/util/runtime.ts#L67-L178) شرط را با داده و AJV ارزیابی و اثر show/hide، enable/disable و readonly را جدا می‌کند؛ شرط تابعی نیز وجود دارد که برای تعریف شرکت‌محور نباید بدون محدودیت پذیرفته شود.

این نمونه برای فرم مبتنی بر Schema مفید است؛ امنیت سرور، Workspace عمومی، persistence و مدیریت وظیفه از این فایل‌ها اثبات نمی‌شود. مسیر انتخاب Renderer و Vue renderer هنوز بررسی نشده است.

## ۲. Puck: Composer و Slot

[resolveComponentData](https://github.com/puckeditor/puck/blob/6ac475f794631dcf65df2cea061fcc0230e67a7e/packages/core/lib/resolve-component-data.ts#L21-L115) resolver تعریف‌شده در config را فراخوانی می‌کند و فرزندان slot را نیز پردازش می‌کند. [isComponentAllowed](https://github.com/puckeditor/puck/blob/6ac475f794631dcf65df2cea061fcc0230e67a7e/packages/core/lib/data/is-component-allowed.ts#L7-L30) قواعد allow/disallow برای slot دارد؛ در صورت وجود disallow، allow صریح تعارض را رفع می‌کند و allow به تنهایی whitelist است. این کنترل ترکیب اجزاست، نه authorization کاربر. درخت سورس تست‌های resolve-data، map-fields، walk-tree و slot دارد؛ اجرا نشده‌اند.

Puck نمونه React است؛ اقتباس الگو به Vue با استفاده مستقیم از کتابخانه یکسان نیست. resolver کدنویسی‌شده توسط توسعه‌دهنده با تعریف محدود مدیر شرکت فرق دارد. مسیر Render و persistence هنوز باز است.

## ۳. NocoBase: ذخیره ساختار رابط

[UiSchemaRepository](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/repository.ts#L42-L153) wrapper تراکنش و تبدیل schema به گره‌های منفرد دارد؛ x-uid و ترتیب فرزند در این مسیر مشاهده می‌شوند. [clearXUidPathCache](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/plugins/@nocobase/plugin-ui-schema-storage/src/server/repository.ts#L155-L174) cache مسیر ancestor را پاک می‌کند. این سازوکار برای تغییر بخشی از رابط بدون بازنویسی کل تعریف ارزش بررسی دارد. تاریخچه انتشار، ACL گره و اتصال واقعی Collection به Renderer هنوز اثبات نشده‌اند.

## ۴. تفکیک قراردادها

| قرارداد | مسئولیت | نمونه شاهد |
|---|---|---|
| Data schema | نوع، قید، رابطه | JSON Forms و تحقیق مدل |
| UI schema | درخت، layout، control | JSON Forms |
| Component registry | نوع جزء و تنظیمات مجاز | Puck config؛ ردیابی کامل باز |
| Slot constraint | ترکیب معتبر فرزندان | Puck |
| Binding | مسیر داده و پارامتر | JSON Forms scope |
| Rule | رفتار نمایشی | JSON Forms runtime |
| UI persistence | شناسه گره و ساختار | NocoBase |
| Action/authorization | اجرای مجاز سمت سرور | نیازمند تحقیق مستقل |

این جدول معماری مصوب نیست. یک UI Schema فرم به تنهایی نیاز داشبورد، جدول، 3D، inbox و action را پوشش نمی‌دهد.

## ۵. آزمون ترکیب

مدیر شرکت از مدل گزارش تولید یک فرم اولیه ایجاد کند، سپس فقط جزء ضایعات را در تب موجود وارد کند. یک نمودار و جدول توقفات نیز به همان context تجهیز و بازه متصل شوند. تغییر مدل منبع باید تغییرات پیشنهادی را با شناسه پایدار جزء، منشأ و نسخه نشان دهد؛ اصلاح دستی بدون تصمیم صریح بازنویسی نشود. انتشار و مجوز اجرای Action باید سمت سرور مستقل از visibility بررسی شوند. همین قرارداد با Skill Gap و سناریوی جدید غیرتولیدی آزموده شود.

## ۶. حدود و ادامه

این برش اولیه سورس است؛ Renderer dispatch، Composer UI، persistence کامل، Vue integration، license و آزمون عملی باقی است. در گذر بعدی مسیرهای واقعی Renderer و طراحی بصری، سپس Context/Rule/Binding با نمونه‌های مستقل از فرم بررسی شوند. نمودارها و HTML طبق توافق تغییر نکرده‌اند.
