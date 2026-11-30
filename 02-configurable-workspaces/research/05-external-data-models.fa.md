# تحقیق بیرونی ۰۱ — مدل اطلاعات و Metadata

این گزارش مستقل از پاسخ‌های قبلی است. مبنا [شکاف‌های هسته](04-core-audit-boundaries.fa.md) و RQ-02/05/07/14/17/23 است. سه نمونه برای مقایسه اولیه سازوکار انتخاب شده‌اند، نه رتبه‌بندی محصول. Commitها از درخت مخازن دریافت و فایل‌های منتخب در همان ref خوانده شدند.

## ۱. NocoBase — Collection و Repository

Commit: `aef527ca06b59b29895e7954a9a8668859e77cac`.

- [Collection، خطوط ۱۰۴ تا ۱۵۴](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/database/src/collection.ts#L104-L154): قرارداد تعریف Collection و Context.
- [validate، خطوط ۲۵۸ تا ۲۹۰](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/database/src/collection.ts#L258-L290): اعتبارسنجی مقادیر با Joi.
- [setField، خطوط ۴۷۱ تا ۵۵۰](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/database/src/collection.ts#L471-L550): کنترل نام، سازگاری نوع ستون و ارجاع به فیلد Collection دیگر؛ در صورت یافتن منبع، گزینه‌های آن با override محلی ترکیب می‌شوند.
- [Repository](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/database/src/repository.ts#L254-L626): لایه دسترسی به مدل Sequelize، query، aggregate، cursor و find؛ RelationRepositoryBuilder در همان فایل وجود دارد.

مسیر مفهومی مشاهده‌شده: تعریف Collection/Field ← مدل ORM ← Repository ← پرس‌وجو. مسیر ذخیره Metadata از UI مدیر، migration و ACL هنوز ردیابی نشده است. استفاده از ORM پویا به‌تنهایی تضمین امنیت یا تغییر امن Schema نیست.

## ۲. Corteza — Module و DAL

Commit: `3835dfc4ac8bd89381753f09042ad147a4502576`، شاخه 2024.9.x.

- [Module](https://github.com/cortezaproject/corteza/blob/3835dfc4ac8bd89381753f09042ad147a4502576/server/compose/types/module.go#L15-L95): شناسه، Namespace، Fields، تنظیم DAL، privacy، revisions و dedup.
- DAL دارای ConnectionID، Ident، Constraints و SystemFieldEncoding است؛ محل ذخیره از تعریف منطقی جدا می‌شود.
- [ModuleField](https://github.com/cortezaproject/corteza/blob/3835dfc4ac8bd89381753f09042ad147a4502576/server/compose/types/module_field.go#L20-L90): تنظیم فیلد و DAL.
- [RecordService.Find](https://github.com/cortezaproject/corteza/blob/3835dfc4ac8bd89381753f09042ad147a4502576/server/compose/service/record.go#L385-L425): قبل از اجرای DAL، مجوز فیلد در filter و sort بررسی می‌شود.
- [Report](https://github.com/cortezaproject/corteza/blob/3835dfc4ac8bd89381753f09042ad147a4502576/server/compose/service/record.go#L334-L380): تبدیل گزارش به pipeline DAL.

نکته قابل انتقال: منع خواندن فیلد کافی نیست؛ filter و sort نیز ممکن است اطلاعات غیرمجاز افشا کنند. تنظیم revisions در مدل وجود دارد، اما اجرای کامل آن و encoding واقعی ذخیره هنوز بررسی نشده است.

## ۳. Frappe — DocType و Metadata مؤثر

Commit: `fa5f0375044b0a3f785306c8d3229ae5ba097349`، شاخه develop.

- [Meta.process](https://github.com/frappe/frappe/blob/fa5f0375044b0a3f785306c8d3229ae5ba097349/frappe/model/meta.py#L146-L180): بارگذاری DocType، افزودن Custom Field، اعمال Property Setter، ساخت cache فیلد، تعیین ستون معتبر و مجوز اختصاصی.
- [Meta](https://github.com/frappe/frappe/blob/fa5f0375044b0a3f785306c8d3229ae5ba097349/frappe/model/meta.py#L184-L300): Link، Dynamic Link، Table و ستون‌های معتبر.
- [Document controller](https://github.com/frappe/frappe/blob/fa5f0375044b0a3f785306c8d3229ae5ba097349/frappe/model/document.py#L156-L295): انتخاب و توسعه controller؛ این مسیر extension کدنویسی است و نباید معادل تعریف بدون کد تلقی شود.
- [read_doc](https://github.com/frappe/frappe/blob/fa5f0375044b0a3f785306c8d3229ae5ba097349/frappe/model/document.py#L440-L452): کنترل مجوز خواندن و اعمال مجوز سطح فیلد.

نکته قابل انتقال: تفکیک تعریف پایه و Metadata مؤثر حاصل از customization. ترتیب override، سازگاری نسخه و بازگشت باید صریح باشند. مسیر migration و UI هنوز بررسی نشده است.

## ۴. مقایسه سازوکارها

| محور | NocoBase | Corteza | Frappe |
|---|---|---|---|
| تعریف منطقی | Collection/Field | Module/ModuleField | DocType/DocField |
| اجرای داده | ORM/Repository | DAL/RecordService | Document/Controller |
| توسعه تعریف | ارجاع فیلد و override | تنظیم DAL و Metadata | Custom Field/Property Setter |
| شاهد امنیت | بررسی ACL باقی است | filter/sort field permission | read_doc field permission |
| شکاف تحقیق | DDL و ACL | encoding و revisions | migration و customization lifecycle |

هیچ‌یک در این مرحله به‌عنوان موتور داده SFP24 انتخاب نشده‌اند. سه رویکرد دیگر نیز باید مستقل بررسی شوند: جدول رابطه‌ای پویا، JSONB با Schema و index، و مدل ترکیبی/ذخیره تخصصی با قرارداد مشترک. این‌ها گزینه تحقیق‌اند، نه ادعای اینکه پروژه‌های بالا دقیقاً از این سه الگو استفاده می‌کنند.

## ۵. آزمون مشترک پیشنهادی

سناریوی Skill Gap و Ordering به‌عنوان دو نمونه متفاوت: مدیر شرکت مدل مهارت، ارزیابی، رابطه شخص و صلاحیت، سفارش و اقلام آن را تعریف کند؛ رابطه چندبه‌چند، قید یکتایی، تاریخ اعتبار، query و aggregation، مجوز فیلد و رکورد، تغییر نوع فیلد با داده قبلی و انتشار نسخه آزموده شوند. سپس یک سناریوی جدید بدون تغییر کد قابلیت عمومی را بیازماید. معیار انتخاب شامل هزینه migration، isolation، performance، قابلیت بازیابی و تجربه مدیر است.

## ۶. حدود شواهد و ادامه

این اولین برش سورس است؛ UI تا persistence، مجوز کامل، تست، مجوز نرم‌افزاری و هزینه ادغام هنوز بررسی نشده‌اند. هیچ پروژه نصب یا اجرا نشده است. در گذر بعدی مسیر تغییر Schema و ذخیره Metadata، روابط و ACL در همین سه نمونه ردیابی می‌شود و گزینه‌های ذخیره دیگر نیز افزوده می‌شوند. نمودارها و HTML طبق درخواست فعلاً دست‌نخورده‌اند.
