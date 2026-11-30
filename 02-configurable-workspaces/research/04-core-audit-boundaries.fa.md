# جمع‌بندی ممیزی هسته و مرزهای تحقیق

مبنا: Commit محصول `19e7678f73351253adb7191a40b11b0cede967ea`. ادامه [چرخه داده و عملیات](03-core-data-lifecycle-and-coverage.fa.md).

## ۱. مصرف واقعی Desk

[AssignedDesk.vue](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/web/src/company/AssignedDesk.vue#L1-L55) انتخاب میز تخصیص‌یافته را انجام می‌دهد و DeskExperiencePreview را رندر می‌کند. متن صریح صفحه: Simulated data; no real reports or device commands are recorded. بنابراین ذخیره و انتساب واقعی تعریف با اجرای واقعی اجزا متفاوت است. برای RQ-06 و RQ-07 باید مسیر عمومی اجرای Component، Binding، Action و اعتبارسنجی سمت سرور بررسی شود؛ انتخاب حفظ یا جایگزینی Desk فعلی باز است.

## ۲. دو مسیر فرمان، نه یک مسیر اثبات‌شده

| مسیر | شاهد | رفتار |
|---|---|---|
| API محصول | [management.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/telemetry/management.ts#L1222-L1298) | gate، منبع فعال، شناسه درخواست، سه فرمان ثابت، TTL ده تا سیصد ثانیه، سقف بیست فرمان outstanding، ثبت queued و Audit |
| سرویس Ingest | [commands.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/services/ingest/server/commands.ts#L1-L90) | کاتالوگ چهار فرمان، قابلیت دستگاه، انقضا، دریافت و نتیجه، تطبیق tenant و device، محدودیت اندازه و پاکسازی نتیجه |

در API محصول تکرار ID با source/method یکسان existing برمی‌گرداند؛ TTL در مقایسه تکرار بررسی نمی‌شود. در Ingest وضعیت received به acknowledged تبدیل می‌شود؛ وضعیت نهایی تغییر نمی‌کند. این دو پیاده‌سازی را نباید بدون اثبات Adapter مشترک یک چرخه واحد دانست. کاتالوگ فعلی مربوط به عامل جمع‌آوری داده است، نه کنترل فیزیکی ماشین. توقف جمع‌آوری معادل توقف ماشین نیست.

[hub.test.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/services/ingest/tests/hub.test.ts#L312-L380) تست موجود برای رد stop_machine، قابلیت فرمان، تفکیک دریافت و موفقیت، جداسازی دستگاه و roundtrip MQTT دارد. تست دیگری در [خطوط ۶۴ به بعد](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/services/ingest/tests/hub.test.ts#L64-L120) جداسازی شرکت را بررسی می‌کند. این تست‌ها در این نوبت اجرا نشده‌اند.

## ۳. ذخیره و امنیت داده صنعتی

[postgres-provision.ts](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/telemetry/postgres-provision.ts#L84-L116) تطابق company_id دیتابیس، نسخه Schema/Contract، Migration و نقش اختصاصی receiver را کنترل می‌کند. مجوزهای INSERT و UPDATE ستون‌های مشخص از هم جدا شده‌اند. [Migration inbox](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/migrations/postgres/002-telemetry-inbox.sql) ساختار inbox و rows را تعریف می‌کند. این شواهد provisioning و مرز دسترسی هستند، نه اثبات writer کامل از دریافت تا telemetry_samples. [reception](https://github.com/hossein-aghaie/sfp24-platform/blob/19e7678f73351253adb7191a40b11b0cede967ea/apps/api/src/telemetry/management.ts#L754-L804) تنظیم گروهی سیاست دریافت است و نباید با دریافت واقعی نمونه اشتباه شود.

## ۴. نتیجه و مسیر تصمیم

| سازوکار | وضع شواهد | پرسش تحقیق |
|---|---|---|
| تعریف و تخصیص Desk | ذخیره واقعی، runtime نمایشی | قرارداد عمومی اجزا و تخصیص زمینه‌ای چگونه؟ |
| هویت و Scope | سرویس و تست موجود | مجوز رکورد شرکت‌تعریف و Action چگونه؟ |
| داده صنعتی | قرارداد، provisioning، resolver و Evidence | writer و قرارداد چندنوعی چگونه؟ |
| فرمان | دو مسیر محدود و تست موجود | قرارداد Action/Receipt و اتصال دو مسیر چگونه؟ |
| چرخه رکورد | پیاده‌سازی تخصصی تولید | lifecycle عمومی بدون اجبار BPMN چگونه؟ |
| Workflow | Editor و preview | موتور و Human Task با حساب محصول چگونه؟ |

این گزارش پایان دور اولیه شناخت هسته است، نه تأیید کامل آن. مسیر writer، اتصال دو مسیر فرمان، تست منفی مجوز در کل محصول و اجرای migration همچنان بازند. در تحقیق بیرونی باید این شکاف‌ها به‌عنوان پرسش مقایسه استفاده شوند، نه الزام حفظ پیاده‌سازی فعلی.

## ۵. دروازه ورود به تحقیق بیرونی

واحد تحقیق سازوکار است، نه محصول. برای هر نمونه خارجی: نسخه/Commit، مسیر سورس، مدل تعریف، مسیر اجرا، وابستگی، مجوز، محدودیت، قابلیت ترکیب و آزمون پذیرش مرتبط ثبت شود. ابتدا مدل داده و تعریف UI، سپس Context/Rule/Binding، فعالیت و Human Task، رخداد و فرمان، انتشار و انتقال تعریف، تجربه مدیر و AI. این ترتیب اجرایی پیشنهادی است و انتخاب معماری محسوب نمی‌شود. بازطراحی هسته مجاز است. بازنگری نمودارها و HTML به گذر مستقل بعدی موکول شده است.
