# 05 – سلامت DirectAdmin و بررسی لایسنس

**وضعیت:** پنل مجدداً فعال و HTTPS معتبر است؛ اصالت نصب، اعتبار لایسنس و مسیر به‌روزرسانی هنوز تأیید نشده است.  
**تاریخ:** 2026-12-01

## 1. هدف

بررسی سرویس DA پیش و پس از تغییرات، تشخیص خطا بدون دستکاری سازوکار لایسنس. برای استفاده مجدد، روی نصب رسمی و تحت پشتیبانی کار کن. وجود سرویس فعال به‌معنی معتبر بودن لایسنس یا امنیت برنامه نیست.

## 2. Pipeline تشخیص (Read-only)

```bash
systemctl status directadmin --no-pager
journalctl -u directadmin -n 100 --no-pager
systemctl show directadmin -p MemoryMax -p MemoryHigh -p OOMPolicy
journalctl -k -n 100 --no-pager
free -h
getenforce
ls -l /usr/local/directadmin/conf/license.key
sha256sum /usr/local/directadmin/directadmin
getent hosts files.directadmin.com
dig +short A files.directadmin.com
```

| بررسی | کاربرد |
|---|---|
| systemctl / journalctl | خطاهای اجرا و restart و license |
| MemoryMax / kernel / free | تشخیص احتمال OOM یا محدودیت cgroup |
| getenforce | وضعیت SELinux؛ لاگ‌های audit در صورت نیاز جداگانه بررسی شوند |
| ls / sha256sum | وجود فایل license و fingerprint باینری؛ بدون افشای محتوا |
| getent / dig | تشخیص تفاوت resolve محلی و DNS عمومی |

در صورت نیاز، `da config-get ssl` و `da version` را امتحان کن. خروجی 137 به معنی termination با SIGKILL است؛ علت آن از عدد 137 به‌تنهایی مشخص نمی‌شود. اطلاعات حساس لاگ را قبل از اشتراک‌گذاری حذف کن.

## 3. رخداد واقعی پس از تغییر hostname

- DA 1.713 توسط ارائه‌دهنده VPS با عنوان shared license نصب شده بود.
- پس از اجرای اسکریپت hostname، `da config-get` با SIGKILL / exit 137 قطع شد.
- پردازه legacy-handler نیز مکرراً کشته شد؛ restart اولیه موفق نبود.
- در لاگ، نبود فایل `/usr/local/directadmin/conf/license.key` گزارش شد: `failed reading license file ... no such file or directory`.
- در بررسی موجود، مدرک روشنی از OOM، محدودیت حافظه cgroup یا denial در audit پیدا نشد. علت دقیق SIGKILL تأیید نشده است.
- فایل `/root/.skip_get_license` وجود داشت.
- فایل hosts شامل `94.182.91.99 files.directadmin.com` بود که با resolve عمومی یکسان نبود.
- سرویس‌های ثالث `checkstatus.service`، `cspdaemon.service` و `cspdafwd.service` مشاهده شدند.
- fingerprint ثبت‌شده باینری DA: `3846d0fa38b8b607de6fc0579a558430a1adf17ccfe2cd22082e0a5fb0a2d028`؛ فقط شناسه مشاهده‌شده است، نه تأیید اصالت.
- آدرس بررسی نسخه `current-version.23j1.dc.min.com` پاسخ NXDOMAIN داشت.
- پس از توقف سرویس و اتصال مجدد، DA دوباره در حال اجرا بود و لاگ به‌روزرسانی موفق license مشاهده شد. اینکه دقیقاً چه عملی آن را بازیابی کرد، مشخص نیست؛ نباید این رخداد را به عنوان روش قطعی رفع خطا ثبت کرد.

## 4. بررسی سلامت پس از بازیابی

```bash
systemctl is-active directadmin
systemctl --failed --no-pager
curl -I --connect-timeout 10 "https://${HOSTNAME_FQDN}:2222/"
```

در پروژه فعلی، DA فعال، Failed Units صفر و HTTPS با پاسخ `HTTP/2 302` به `/evo/` ثبت شد. TLS معتبر در مرحله 07 نصب شده است.

## 5. اقدام‌های پیشنهادی قبل از داده واقعی (انجام نشده)

از ارائه‌دهنده مستند اعتبار license رسمی، منشأ باینری، hash معتبر نسخه، مسیر دریافت update، علت override DNS و نقش سرویس‌های ثالث را بخواه. از یک کانال مستقل با پشتیبانی DirectAdmin تطبیق بده. اگر اعتبار و اصالت اثبات نشد، راه امن‌تر راه‌اندازی مقصد تمیز با نصب و لایسنس رسمی قبل از انتقال صندوق‌هاست.

- هیچ سرویس ثالثی را بدون شناخت و برنامه بازگشت حذف یا غیرفعال نکن.
- فایل license یا binary را با فایل غیررسمی جایگزین نکن. override hosts را برای دور زدن license ایجاد نکن.
- update اجباری یا restart مکرر قبل از بررسی و داشتن کنسول/بکاپ انجام نشود.
- SELinux Permissive نیز ریسک جداگانه است؛ برنامه بازگشت ایمن به policy مناسب نیاز دارد.

## 6. Gate

- [x] DA و رابط HTTPS فعال و آزمایش شد.
- [x] نشانه‌های خطا و مسیرهای بررسی ثبت شد.
- [ ] اصالت binary، مجوز استفاده و مسیر update به‌طور مستقل تأیید شود.
- [ ] علت رخداد و نقش سرویس‌های ثالث مشخص شود.
- [ ] پیش از مهاجرت واقعی، ریسک نصب غیرقابل اعتماد برطرف شود.

مرجع رسمی: https://docs.directadmin.com/ — مستندات نصب، لایسنس و به‌روزرسانی نسخه مربوطه.
