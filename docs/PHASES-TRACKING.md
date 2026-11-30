# تابلوی ردیابی فازها (جایگزین Issueها)

**نکته:** ساخت Issue از طریق ابزار فعلی با خطای `missing required parameter: title` مواجه شد؛ تا رفع آن، این فایل مرجع رسمی ردیابی است. هر تیک فقط پس از تأیید در محیط واقعی زده شود.

| فاز | عنوان | شاخه کاری | وضعیت | معیار پذیرش |
|---|---|---|---|---|
| ۰ | شبکه امنیتی و بکاپ | `staging/phase-0-safety` | 🟡 در انتظار اقدام هاست | تیک خوردن همه موارد زیر |
| ۱ | اصلاحات امنیتی فوری (۲۴–۴۸ ساعت) | `staging/phase-1-security` (بعداً) | ⚪ شروع نشده | 403/404 برای مسیرهای حساس + هدرهای امنیتی در اسکن خارجی |
| ۲ | کیفیت کد و یکپارچه‌سازی (هفته ۱) | `staging/phase-2-quality` (بعداً) | ⚪ شروع نشده | merge/بستن ۳ شاخه fix + smoke test سبز |
| ۳ | کارایی و SEO (هفته ۲) | `staging/phase-3-perf-seo` (بعداً) | ⚪ شروع نشده | Lighthouse موبایل Perf ≥۹۰ و SEO ≥۹۵ |
| ۴ | پایداری و عملیات (ماه ۱) | `staging/phase-4-ops` (بعداً) | ⚪ شروع نشده | یک ماه بدون outage + بکاپ هفتگی خودکار verify شده |

---

## فاز ۰ — چک‌لیست
**سمت Git (انجام شده — commit `afb5ba6`):**
- [x] شاخه بازگشت `backup/prod-baseline-20261201` از `main` (SHA `b358b36`)
- [x] شاخه کاری `staging/phase-0-safety`
- [x] `BASELINE.md`، `docs/PHASE-ZERO.md`، `docs/ROADMAP-TO-9.md`

**سمت هاست (دستی — توسط کاربر):**
- [ ] بکاپ DB: `mysqldump -u DB_USER -p --single-transaction --routines --triggers DB_NAME > postyar-db-$(date +%F-%H%M).sql && gzip postyar-db-*.sql`
- [ ] بکاپ فایل: `tar -czf postyar-files-$(date +%F-%H%M).tar.gz public_html postelrobbal`
- [ ] Checksum: `sha256sum postyar-files-*.tar.gz > postyar-files.sha256 && sha256sum -c postyar-files.sha256`
- [ ] کپی بکاپ‌ها به مکان خارج از هاست
- [ ] ثبت تعداد و حجم جداول DB
- [ ] اعلام Freeze Rule (ممنوعیت ویرایش مستقیم روی هاست)

---

## فاز ۱ — چک‌لیست (بعد از تکمیل فاز ۰)
- [ ] مسدودسازی وب‌دسترسی به `postelrobbal/private`، `config`، `logs`، `storage`، `.env*` در `.htaccess`
- [ ] هدرهای امنیتی: `X-Frame-Options`، `X-Content-Type-Options`، `Referrer-Policy`، `Permissions-Policy`، HSTS، CSP
- [ ] حذف `public_html/49958912.txt` و پوشه `tmp/` و محتوای debug
- [ ] مرور endpointهای `postelrobbal/api`: اعتبارسنجی ورودی + rate limit + عدم لو رفتن پیام سرور
- [ ] اطمینان از خارج بودن `.env` واقعی از web root و نبود آن در Git
- [ ] غیرقابل‌فراخوانی بودن عمومی کرون‌جاب‌ها و وورکرها (`scheduler/`، `workers/`)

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
