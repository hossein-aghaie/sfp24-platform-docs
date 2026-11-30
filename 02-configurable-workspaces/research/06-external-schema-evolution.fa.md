# تحقیق بیرونی ۰۲ — تکامل مدل، رابطه و امنیت

ادامه [مدل اطلاعات](05-external-data-models.fa.md) با همان سه Commit ثابت. تمرکز RQ-02، RQ-17، RQ-19، RQ-23؛ شواهد استاتیک، بدون اجرای تست.

## ۱. NocoBase

[Collection.sync](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/database/src/collection.ts#L941-L976) مدل جاری، هدف رابطه و مدل واسط through را جمع می‌کند و Sequelize.sync را به‌طور پیش‌فرض با force=false و alter.drop=false اجرا می‌کند. این پیش‌فرض از حذف خودکار ستون جلوگیری می‌کند اما تضمین نمی‌کند همه تغییر نوع‌ها بدون اتلاف یا قفل انجام شوند. امکان syncOptions دیگر وجود دارد. [removeFieldFromDb](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/database/src/collection.ts#L623-L708) مسیر مستقل حذف فیزیکی است.

[checkQueryPermission](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/plugins/@nocobase/plugin-acl/src/server/middlewares/check-query-permission.ts#L14-L39) کنترل مجوز query و پاسخ 403 دارد. [checkChangesWithAssociation](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/plugins/@nocobase/plugin-acl/src/server/middlewares/check-change-with-association.ts#L107-L160) و [processAssociationChild](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/plugins/@nocobase/plugin-acl/src/server/middlewares/check-change-with-association.ts#L446-L547) تغییر رکورد مرتبط و scope را جدا بررسی می‌کنند. نباید مجوز ویرایش والد را مجوز ویرایش همه فرزندان فرض کرد. مسیر UI و ذخیره Metadata هنوز کامل ردیابی نشده است.

## ۲. Corteza

[updateModuleFields](https://github.com/cortezaproject/corteza/blob/3835dfc4ac8bd89381753f09042ad147a4502576/server/compose/service/module.go#L836-L945) اعتبار شناسه ماژول، نام رزرو شده و handle را کنترل می‌کند. فیلد حذف‌شده با DeletedAt مشخص و به مسیر حذف store داده می‌شود. در صورت وجود رکورد، نام و Kind قبلی عمداً بازگردانده می‌شوند؛ توضیح سورس صراحتاً نبود پشتیبانی تغییر نام و نوع را بیان می‌کند. بنابراین وجود DAL به معنای مهاجرت خودکار همه تغییرات نیست.

[DalModelReplace](https://github.com/cortezaproject/corteza/blob/3835dfc4ac8bd89381753f09042ad147a4502576/server/compose/service/module.go#L1155-L1191) تغییر مدل و Alteration را از طریق مدیر Schema پیگیری می‌کند. [ComposeRecordCreate/Update](https://github.com/cortezaproject/corteza/blob/3835dfc4ac8bd89381753f09042ad147a4502576/server/compose/dalutils/records.go#L98-L116) مسیر دسترسی رکورد به DAL است. نحوه اعمال Alteration و حذف فیزیکی داده هنوز نیازمند ردیابی است.

## ۳. Frappe

[CustomField.on_update/on_trash](https://github.com/frappe/frappe/blob/fa5f0375044b0a3f785306c8d3229ae5ba097349/frappe/custom/doctype/custom_field/custom_field.py#L231-L266) اعتبارسنجی، پاکسازی cache و updatedb را فراخوانی می‌کند؛ هنگام حذف، Property Setter و ارجاع layout را نیز پاک می‌کند. [schema.py](https://github.com/frappe/frappe/blob/fa5f0375044b0a3f785306c8d3229ae5ba097349/frappe/database/schema.py#L24-L113) تولید تعریف ستون و sync/create/alter را دارد.

[rename_fieldname](https://github.com/frappe/frappe/blob/fa5f0375044b0a3f785306c8d3229ae5ba097349/frappe/custom/doctype/custom_field/custom_field.py#L423-L469) نیازمند System Manager است؛ تغییر نام فیلد سیستمی ممنوع است، تعارض ستون بررسی می‌شود، سپس ستون و Metadata و برخی ارجاعات به‌روزرسانی می‌شوند. توضیح کد به implicit commit در ALTER اشاره می‌کند؛ این توضیح را نباید به همه موتورهای DB تعمیم داد. کامل بودن اصلاح فرمول، گزارش و گردش‌کار از این تابع اثبات نمی‌شود.

## ۴. مقایسه تغییر تعریف

| تغییر | NocoBase | Corteza | Frappe |
|---|---|---|---|
| افزودن فیلد | sync مدل و رابطه | ایجاد Field با ID | updatedb |
| تغییر نوع با داده موجود | نیازمند آزمون ORM/DB | بازگرداندن Kind قبلی | مسیر schema؛ تبدیل خاص هنوز نامعلوم |
| تغییر نام | نیازمند ردیابی | بازگرداندن نام قبلی | مسیر اختصاصی مدیر |
| حذف | sync پیش‌فرض بدون drop؛ حذف مستقل | DeletedAt و store delete | پاکسازی ارجاع layout؛ حذف فیزیکی نامعلوم |
| رابطه | sync هدف و through؛ ACL فرزند | DAL؛ ردیابی semantics باقی | Link/Table؛ ردیابی FK باقی |

## ۵. گزینه‌های مستقل ذخیره

| گزینه | قوت مورد انتظار | هزینه/ریسک قابل آزمون |
|---|---|---|
| جدول پویا | SQL و قیدهای بومی | DDL، قفل، migration |
| JSONB + Schema | تغییر انعطاف‌پذیر شکل رکورد | اعتبارسنجی، index هدفمند، قید بین رکورد |
| EAV نوع‌دار | ویژگی‌های پراکنده | join/pivot و قید یکتایی |
| Hybrid | هویت و روابط ثابت، payload متغیر | دوگانگی query و همگامی |
| Federated | مصرف سرویس‌های تخصصی | latency، consistency و مجوز بین منابع |

مستندات [PostgreSQL 16 JSON](https://www.postgresql.org/docs/16/datatype-json.html#JSON-INDEXING) تفاوت GIN عمومی و jsonb_path_ops را توضیح می‌دهد. [PostgreSQL 17 ALTER TABLE](https://www.postgresql.org/docs/17/sql-altertable.html) نشان می‌دهد تغییر نوع غالباً بازنویسی جدول می‌خواهد و بعضی قیدها با NOT VALID و VALIDATE CONSTRAINT مرحله‌ای قابل اعمال‌اند. این امکانات به معنی حذف نیاز به migration نیستند. هیچ benchmark انجام نشده است.

## ۶. قرارداد آزمون مشترک: تغییر تعریف پس از انتشار

مثال Skill Gap: شرکت امتیاز متنی را به عدد تبدیل می‌کند. ۹۰، ۸۵، «قبول» و مقدار خالی در داده نمونه وجود دارند؛ تبدیل دو مقدار نخست ممکن است، دو مقدار دیگر نیازمند سیاست صریح‌اند. فرم، ماتریس، شرایط صلاحیت و گزارش تاریخی به فیلد وابسته‌اند. رفتار مطلوب باید در PoC بررسی شود:

1. شناسه پایدار فیلد از عنوان نمایشی جدا باشد.
2. وابستگی‌ها پیش از انتشار نمایش داده شوند؛ تغییر ناسازگار بدون سیاست تبدیل منتشر نشود.
3. dry-run تعداد تبدیل‌پذیر، نامعتبر و نامعلوم را نشان دهد؛ مقدار نامعلوم صفر نشود.
4. مهاجرت قابل توقف/ادامه، با کنترل نوشتن همزمان و حفظ شواهد قبلی آزموده شود.
5. نسخه قبلی تعریف و تاریخچه قابل خواندن بماند؛ rollback تعریف معادل rollback داده فرض نشود.
6. ACL در خواندن، نوشتن، رابطه، filter، sort، aggregate و export آزموده شود. نمایش UI مرز امنیت نیست.

سناریوی دوم: Ordering با اقلام چندردیفی، قید یکتایی، حذف مرجع و رابطه چندبه‌چند؛ مقایسه هزینه query و migration. سناریوی سوم: داده صنعتی از منبع تخصصی با قرارداد واحد و بازه، بدون اجبار کپی همه نمونه‌ها در مدل عمومی.

## ۷. ادامه

این گذر محدودیت‌های واقعی تغییر تعریف را روشن کرد. هنوز مسیر UI تا ذخیره Metadata، semantics کامل رابطه، encoding، license و آزمون اجرایی بازند. در مرحله بعد مدل UI و اتصال آن به Metadata (نه تولید فرم ثابت) بررسی شود؛ پرسش‌های باز داده در کارنامه تحقیق باقی بمانند. هیچ معماری یا ابزار انتخاب نشده و فایل‌های HTML و نمودارها تغییر نکرده‌اند.
