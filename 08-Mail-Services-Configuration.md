# 08 – بررسی Exim، Dovecot و سازگاری مهاجرت

**وضعیت:** تنظیمات نصب‌شده و TLS بررسی شدند؛ صندوق واقعی و سازگاری داده هنوز آزموده نشده است.  
**تاریخ:** 2026-12-01

## 1. هدف و محدوده

ثبت تنظیمات مقصد برای حفظ ایمیل‌ها، رمزها و شناسه پیام‌ها در مهاجرت CentOS/Dovecot 2.3 به AlmaLinux/Dovecot 2.4. این مستند بررسی تنظیمات است، نه دستور کپی فایل‌های کانفیگ قدیمی. DirectAdmin قالب‌های سرویس را مدیریت می‌کند؛ انتقال مستقیم exim.conf یا dovecot.conf قدیمی می‌تواند ناسازگار باشد.

## 2. بررسی Exim (Read-only)

```bash
exim -bV
exim -bP primary_hostname
exim -bP daemon_smtp_ports
exim -bP tls_certificate
exim -bP tls_privatekey
exim -bpc
systemctl is-active exim
```

نسخه، hostname، پورت‌ها، مسیر cert/key (نه محتوا)، تعداد پیام‌های صف و وضعیت سرویس. تعداد صف مقصد در آخرین شواهد ثبت نشده؛ پیش از تست آن را بررسی کن.

### مقادیر واقعی

| پارامتر | مقدار |
|---|---|
| Exim | 4.100.1 |
| primary_hostname | af-emails.azinforge.com |
| daemon_smtp_ports | 25 : 587 : 465 |
| tls_certificate | /etc/exim.cert |
| tls_privatekey | /etc/exim.key |
| TLS پورت 25/587 | STARTTLS معتبر |
| TLS پورت 465 | SMTPS معتبر |

## 3. بررسی Dovecot (Read-only)

```bash
dovecot --version
doveconf -n
systemctl is-active dovecot
```

`doveconf -n` تنظیمات مؤثر غیراستاندارد را نشان می‌دهد. قبل از اشتراک‌گذاری، secret یا مسیر حساس را بررسی کن؛ محتویات private key یا password hash را منتشر نکن. Dovecot 2.4 در syntax با 2.3 تفاوت دارد؛ از راهنمای نسخه استفاده کن.

### مقادیر واقعی مشاهده‌شده

| پارامتر | مقدار |
|---|---|
| Dovecot / Pigeonhole | 2.4.5 / 2.4.5 |
| mail_driver | maildir |
| mail_path | ~/Maildir (مسیر مؤثر هر کاربر مجازی باید جداگانه تست شود) |
| mail_plugins | quota=yes, mail_compress=yes |
| mail_compress_write_method | خالی؛ نوشتن فشرده فعال مشاهده نشد |
| quota_driver | maildir |
| auth_allow_weak_schemes | yes |
| auth_mechanisms | plain |
| auth_allow_cleartext | no |
| passdb مجازی | passwd-file، CRYPT، /etc/virtual/%{user \| domain}/passwd و passwd_alt |
| passdb سیستمی | PAM |
| ssl | yes |
| ssl_min_protocol | TLSv1.2 |
| ssl_server cert_file | /etc/exim.cert |
| pop3_uidl_format | %{uid \| hex(8)}%{uidvalidity \| hex(8)} |

امکان خواندن ایمیل‌های فشرده به کمک mail_compress محتمل است و باید با نمونه داده آزموده شود؛ وجود plugin به تنهایی ضمانت سازگاری همه پیام‌ها نیست. `auth_allow_weak_schemes=yes` برای سازگاری احتمالی hashهای قدیمی قابل توجه است اما ریسک امنیتی دارد؛ پس از آزمون و برنامه ارتقای hash بررسی شود. PLAIN روی TLS معتبر قابل استفاده است؛ auth_cleartext=no مانع احراز هویت ناامن طبق policy تنظیم‌شده است.

### تطبیق UIDL

مبدأ Dovecot 2.3.20 دارای `pop3_uidl_format = %08Xu%08Xv` بود. معادل تنظیم مشاهده‌شده مقصد از UID و UIDVALIDITY به صورت hex هشت‌رقمی استفاده می‌کند. این تطبیق تنظیم، شرط لازم برای حفظ UIDL است، نه اثبات حفظ UIDL واقعی؛ باید خروجی UIDL نمونه قبل و بعد از انتقال مقایسه شود تا Outlook POP3 پیام‌ها را دوباره دانلود نکند.

## 4. بررسی مسیرهای DirectAdmin

```bash
cat /etc/virtual/domains
cat /etc/virtual/domainowners
ls -ld /home /etc/virtual
```

در بررسی قبل از ساخت پکیج آزمایشی، `/etc/virtual/domains` فقط hostname جدید را داشت و domainowners خالی بود. دایرکتوری‌های admin، almalinux و tmp در home مشاهده شده بودند. پس از ساخت User آزمایشی باید وضعیت جدید بررسی شود؛ نتیجه ساخت User هنوز ثبت نشده است.

## 5. TLS و ارتباط با کلاینت‌ها

تست 7 پورت در [مرحله 07](07-SSL-and-Automatic-Renewal.md) موفق بود؛ با این حال TLS برای hostname جدید صادر شده است. اگر کاربران موجود از `mail.azinforge.com` یا هر نام دیگری استفاده می‌کنند، پیش از Cutover نام و SAN گواهینامه/مسیر SNI را طراحی و آزمون کن. صرف معتبر بودن گواهینامه `af-emails.azinforge.com` به معنی اعتبار برای نام قبلی نیست.

پورت‌های 993/995 برای IMAP/POP3 با TLS و 465/587 برای SMTP AUTH در طراحی آزمون استفاده شوند. هیچ رمز واقعی در shell history، فایل مستند یا لاگ چاپ نشود.

## 6. Gate سازگاری داده (هنوز انجام نشده)

- [ ] تطبیق حساب سیستمی `azinforg` و 36 صندوق مجازی مبدأ، مالکیت و UID/GID؛ فرض نشود UID/GID مقصد برابر مبدأ است.
- [ ] بررسی CRYPT و hashها با حساب نمونه کنترل‌شده؛ عدم تغییر رمز واقعی بدون هماهنگی.
- [ ] حفظ Maildir و metadata (به‌خصوص dovecot-uidlist و UIDVALIDITY) و آزمون POP UIDL/IMAP UID.
- [ ] آزمون خواندن پیام‌های فشرده و غیر فشرده، پوشه‌ها، flags و تعداد پیام‌ها.
- [ ] بررسی alias، forwarder، Sieve، DKIM، quota و SPF/DMARC به تفکیک دامنه.
- [ ] مقایسه مستقل قبل و بعد و تست Outlook با پروفایل آزمایشی.

این مرحله تغییر مستقیم کانفیگ Exim/Dovecot نداشت؛ نصب TLS از طریق DA در مرحله 07 انجام شد. اگر بعداً تغییر لازم باشد ابتدا بکاپ امن config و templateهای DA و بررسی syntax، سپس تست و rollback طراحی شود.

مرجع نسخه: https://doc.dovecot.org/ و https://www.exim.org/docs.html
