# تابلوی ردیابی فازها (جایگزین Issueها)

**نکته:** ساخت Issue از طریق ابزار فعلی با خطای `missing required parameter: title` مواجه شد؛ تا رفع آن، این فایل مرجع رسمی ردیابی است. هر تیک فقط پس از تأیید در محیط واقعی زده شود.

| فاز | عنوان | شاخه کاری | وضعیت | معیار پذیرش |
|---|---|---|---|---|
| ۰ | شبکه امنیتی و بکاپ | `staging/phase-0-safety` | بکاپ گرفته شد — در انتظار checksum و کپی خارج از هاست | تیک خوردن همه موارد زیر |
| ۱ | اصلاحات امنیتی فوری (۲۴–۴۸ ساعت) | `staging/phase-1-security` | کد آماده — در انتظار مرور و دیپلوی کنترل‌شده | 403/404 برای مسیرهای حساس + هدرهای امنیتی در اسکن خارجی |
| ۲ | کیفیت کد و یکپارچه‌سازی (هفته ۱) | `staging/phase-2-quality` (بعداً) | شروع نشده | merge/بستن ۳ شاخه fix + smoke test سبز |
| ۳ | کارایی و SEO (هفته ۲) | `staging/phase-3-perf-seo` (بعداً) | شروع نشده | Lighthouse موبایل Perf ≥۹۰ و SEO ≥۹۵ |
| ۴ | پایداری و عملیات (ماه ۱) | `staging/phase-4-ops` (بعداً) | شروع نشده | یک ماه بدون outage + بکاپ هفتگی خودکار verify شده |

---

## فاز ۰ — چک‌لیست
**سمت Git (انجام شده — commit `afb5ba6`):**
- [x] شاخه بازگشت `backup/prod-baseline-20261201` از `main` (SHA `b358b36`)
- [x] شاخه کاری `staging/phase-0-safety`
- [x] `BASELINE.md`، `docs/PHASE-ZERO.md`، `docs/ROADMAP-TO-9.md`

**سمت هاست (دستی):**
- [x] بکاپ DB (تأیید کاربر — تاریخ: 2026-12-01)
- [x] بکاپ فایل‌ها (تأیید کاربر — تاریخ: 2026-12-01)
- [ ] صحت‌سنجی checksum: اجرای `sha256sum -c postyar-files.sha256`
- [ ] کپی بکاپ‌ها به مکان خارج از هاست (کلود یا سخت‌افزار جدا) — بکاپ روی خود هاست، بکاپ نیست
- [ ] ثبت تعداد و حجم جداول DB (برای مقایسه پس از restore)
- [x] Freeze Rule اعلام شد (ممنوعیت ویرایش مستقیم روی هاست — فعال از 2026-12-01)

---

## فاز ۱ — چک‌لیست
- [x] مسدودسازی وب‌دسترسی به پوشه‌های حساس: تأیید معماری — کل `postelrobbal` خارج از web root است (`PassengerAppRoot /home/postyarh/postelrobbal/api`)؛ ۱۲ فایل `.htaccess` دفاع‌درعمق اضافه شد (config، logs، private، storage، run، reports، scripts، database، postman، postyar-bale-recovery، scheduler، workers)
- [x] هدرهای امنیتی: HSTS اضافه شد (`max-age=31536000; includeSubDomains`)؛ X-Frame-Options، nosniff، Referrer-Policy، Permissions-Policy و CSP از قبل موجود بودند
- [x] حذف `public_html/49958912.txt`؛ مسدودسازی HTTP مسیر `/tmp/` با حفظ `restart.txt` (نشانگر ری‌استارت Passenger)؛ مسدودسازی پسوندهای حساس: sql، bak، old، orig، save، swp، log، ini، conf، sh، yml، yaml
- [x] `.env` واقعی خارج از web root و خارج از Git (فقط `.env.example` در ریپو) — تأیید از روی معماری Passenger
- [ ] مرور endpointهای `postelrobbal/api`: اعتبارسنجی ورودی + rate limit + عدم لو رفتن پیام سرور (قدم بعدی — فاز ۱ بخش دوم)
- [ ] تأیید نهایی پس از دیپلوی: پاسخ 403 برای `/tmp/` و پسوندهای حساس + حضور HSTS در اسکن خارجی

**Commits فاز ۱:** `a1a5648` (سخت‌سازی htaccess + ۱۲ مسدودساز) ، `77feebe` (حذف فایل زائد)

---

## فاز ۲ — چک‌لیست
- [ ] ادغام/بستن ۳ شاخه fix (اولویت: `fix/landing-brand-logos-enamad-footer`)
- [ ] رفع تکرار `postelrobbal/public_html` — منبع حقیقت واحد دیپلوی
- [ ] اسکریپت smoke test پس از هر دیپلوی
- [ ] GitHub Action سبک: lint + smoke test روی `main`
- [ ] مستندسازی `.env.example` با توضیح فارسی هر متغیر

## فاز ۳ — چک‌لیست
- [ ] فشرده‌سازی تصاویر و lazy-loading
- [ ] Cache-Control در `.htaccess` (طولانی برای fonts)
- [ ] هماهنگی `sitemap.xml` و `robots.txt` با صفحات واقعی (بدون ۴۰۴)
- [ ] Open Graph و Schema.org روی landing و صفحات SEO
- [ ] بهبود `sw.js` و مسیر offline

## فاز ۴ — چک‌لیست
- [ ] بکاپ هفتگی خودکار (کرون) + نگهداری ۴ نسخه + انتقال ابری
- [ ] مانیتورینگ uptime هر ۵ دقیقه (`/` + یک endpoint) + هشدار
- [ ] چرخش لاگ‌های `postelrobbal/logs/`
- [ ] ثبت Runbook حوادث و rollback
