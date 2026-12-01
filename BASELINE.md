# BASELINE — وضعیت مرجع پروداکشن (Snapshot)

> این فایل نقطه مرجع «قبل از هر اصلاح» است. هیچ تغییری نباید بدون ثبت در این سند روی پروداکشن اعمال شود.

## ۱) وضعیت Git
| مورد | مقدار |
|---|---|
| تاریخ ثبت Baseline | 2026-12-01 |
| SHA مرجع (main) | `b358b36f5eaa75bd522d9bdb06dc90cc908b26e1` |
| پیام کامیت | "Initial project upload" (2026-11-23) |
| شاخه Rollback | `backup/prod-baseline-20261201` (قرارداد: protected تلقی شود، هیچ push مستقیم) |
| شاخه کاری فازها | `staging/phase-0-safety` (و بعد از آن `staging/phase-1-hotfix` ...) |
| شاخه‌های fix باز | `fix/bale-multiphoto-album-delivery`، `fix/cross-platform-album-delivery`، `fix/landing-brand-logos-enamad-footer` |

## ۲) نقشه ساختار ریپو
| مسیر | نقش | وضعیت در پروداکشن |
|---|---|---|
| `public_html/` | سایت عمومی (Landing + صفحات SEO + PWA + `sw.js`) | زنده روی دامنه `postyarhub.ir` |
| `postelrobbal/` | اپلیکیشن اصلی: `api`، `app`، `config`، `database`، `scheduler`، `workers`، `wordpress-plugin` | اجرا روی هاست |
| `postelrobbal/private/` | فقط شامل `storage` — باید از دسترسی وب مسدود شود | حیاتی |
| `postelrobbal/config/` | `.env.example` + `load-env.cjs` (فایل واقعی `.env` فقط روی هاست باشد) | بررسی شود |
| `postelrobbal/logs/` و `postelrobbal/storage/` | لاگ و داده داخلی — نباید از وب سرو شوند | حیاتی |

## ۳) چیزهایی که قبل از فاز ۱ باید روی هاست تأیید شود (بدون تغییر کد)
1. وجود فایل واقعی `.env` فقط در سرور و **خارج از** ریشه وب؛ مطمئن شوید `.env` در هیچ مسیر عمومی نیست.
2. پیام موفقیت/خطای `POST` به `api/` از یک IP بیرونی تست شود (نمی‌توان کد را از ریپو اجرا کرد — تست روی محیط staging هاست).
3. حجم دقیق دیتابیس و تعداد جداول، قبل از بکاپ ثبت شود (برای مقایسه بعد از restore).

## ۴) امتیاز مرجع ممیزی
امتیازهای هر حوزه (امنیت، کیفیت کد، کارایی، SEO، پایداری، دیپلوی) طبق گزارش ممیزی ثبت‌شده در گفتگو در نظر گرفته می‌شود؛ ملاک پذیرش هر فاز، «معیار پذیرش» در `docs/ROADMAP-TO-9.md` است نه عدد خام. هر فاز باید پس از اجرا، دوباره ممیزی شود تا امتیاز ≥ ۹ تأیید گردد.
