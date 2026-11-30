# تحقیق بیرونی ۰۴ — تولید اولیه و اجرای رابط

ادامه [مدل رابط](07-external-ui-composition.fa.md)، با همان Commitهای ثابت.

## ۱. JSON Forms: تولید و dispatch در Vue

[generateUISchema](https://github.com/eclipsesource/jsonforms/blob/fe789f416c47c7e6685fcec93cea333ba9b7725e/packages/core/src/generators/uischema.ts#L113-L213) ارجاع schema را resolve می‌کند، نوع nullable را برای تولید UI ساده می‌کند، خواص object ریشه را پیمایش و Control با scope می‌سازد. object و array تو در تو به renderer مربوط واگذار می‌شوند. generateDefaultUISchema در انتهای فایل layout پیش‌فرض می‌سازد. این تولید اولیه است، نه ادغام تغییرات دستی یا تولید داشبورد.

[DispatchRenderer.vue](https://github.com/eclipsesource/jsonforms/blob/fe789f416c47c7e6685fcec93cea333ba9b7725e/packages/vue/src/components/DispatchRenderer.vue#L1-L60) با maxBy و tester روی UI schema، data schema و context تنظیمات renderer را انتخاب می‌کند؛ نبود renderer یا امتیاز -1 به UnknownRenderer می‌رسد. سپس Vue component پویا و slotها را render می‌کند. رفتار tie و مدیریت نسخه registry هنوز بررسی نشده‌اند.

## ۲. Puck: قرارداد جزء و runtime مستقل از editor

[ComponentConfig](https://github.com/puckeditor/puck/blob/6ac475f794631dcf65df2cea061fcc0230e67a7e/packages/core/types/Config.tsx#L32-L102) render، defaultProps، fields، resolveFields، resolveData و resolvePermissions را تعریف می‌کند. triggerهای resolveData شامل insert، replace، load، force و move هستند. این hookها کد توسعه‌دهنده‌اند، نه زبان امن مدیر شرکت. permissions اینجا نباید معادل مجوز API فرض شود.

[Render](https://github.com/puckeditor/puck/blob/6ac475f794631dcf65df2cea061fcc0230e67a7e/packages/core/components/Render/index.tsx#L35-L124) config و data و metadata را می‌گیرد، root/content پیش‌فرض می‌سازد، isEditing=false و editMode=false را اعمال و root renderer یا DropZoneRenderPure را اجرا می‌کند. این شاهد تفکیک runtime از editor است؛ اجرای کامل هر جزء و ذخیره انتشار هنوز بررسی نشده است.

## ۳. NocoBase: اجرای تعریف دریافت‌شده

[RemoteSchemaComponent](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/client/src/schema-component/core/RemoteSchemaComponent.tsx#L41-L94) با uid و getProperties یا getJsonSchema درخواست می‌کند، وضعیت loading و نبود schema را مدیریت می‌کند، schemaTransform و scope/components را به SchemaComponent می‌دهد؛ FormProvider اختیاری است.
[SchemaComponent](https://github.com/nocobase/nocobase/blob/aef527ca06b59b29895e7954a9a8668859e77cac/packages/core/client/src/schema-component/core/SchemaComponent.tsx#L56-L122) schema را به Formily Schema تبدیل می‌کند، context و onChange را منتقل و NocoBaseRecursionField را اجرا می‌کند. مسیر memoized در خطوط ۳۷ تا ۳۹ schema اولیه را memo می‌کند؛ نباید refresh خودکار همه تغییرات را فرض کرد. مسیر endpoint و renderer نهایی هنوز باز است.

## ۴. نتیجه مقایسه

| سازوکار | شاهد | محدودیت |
|---|---|---|
| تولید UI از schema | JSON Forms generator | فرم اولیه، نه ادغام |
| انتخاب renderer | JSON Forms Vue | سازگاری و fallback، نه authorization |
| قرارداد جزء | Puck config | React و hook توسعه‌دهنده |
| runtime مستقل | Puck Render | انتشار و persistence بیرونی |
| بارگذاری بخشی از UI | NocoBase remote uid | API و ACL کامل باز |
| context و تغییر فرزند | NocoBase recursion | رفتار refresh نیازمند تست |

## ۵. فرضیه قابل آزمون برای SFP24

تعریف جزء می‌تواند شناسه پایدار، نوع، نسخه قرارداد، تنظیمات، binding، slot و provenance داشته باشد. تولید از مدل اطلاعات یا BPMN صرفاً پیشنهاد یک زیر‌درخت باشد. هنگام تغییر منبع، مقایسه سه‌طرفه تعریف تولیدشده قبلی، تغییر دستی فعلی و پیشنهاد جدید آزموده شود. نمونه: فیلد ضایعات با عنوان دستی و شرط نمایش تغییر کرده است؛ تغییر نوع منبع باید تعارض را گزارش کند، نه بازنویسی خاموش. حذف renderer باید خطای قابل تشخیص بدهد، نه اجرای جزء ناسازگار. این مدل فرضیه تحقیق است نه انتخاب معماری.

## ۶. دروازه آزمون و ادامه

آزمون پیشنهادی: ایجاد فرم از schema، افزودن تنها یک جزء به تب موجود، تغییر دستی، تولید مجدد، حفظ شناسه و binding، اجرای نسخه منتشرشده بدون editor، fallback renderer ناموجود، رد action غیرمجاز سمت سرور. هیچ تست اجرا نشده است. JSON Forms در فایل generator سربرگ MIT دارد؛ NocoBase در فایل‌های خوانده‌شده AGPL-3.0/Commercial اعلام می‌کند. بررسی کامل license و وابستگی‌ها (از جمله Puck) باز است. گذر بعدی Context/Rule/Binding با نمونه‌های مستقل از فرم و معماری رخداد/تعامل بین اجزا است. نمودار و HTML تغییر نکرده‌اند.
