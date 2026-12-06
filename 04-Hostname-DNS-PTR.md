# 04 – Hostname، DNS و Reverse DNS

**وضعیت:** hostname، A و PTR مقصد تنظیم و تأیید شده‌اند.  
**تاریخ:** 2026-12-01

## 1. هدف و پیش‌نیاز

تعریف FQDN یکتا برای سرور، تطبیق DNS مستقیم و معکوس و فراهم کردن هویت TLS/SMTP. تغییر hostname در DirectAdmin باید با ابزار رسمی و پس از بررسی سلامت لایسنس انجام شود. IP و hostname جدید نباید با سرور مبدأ تداخل داشته باشند.

## 2. بررسی اولیه (Read-only)

```bash
hostnamectl
hostname -f
cat /etc/hosts
dig +short NS "$DOMAIN"
dig +short A "$HOSTNAME_FQDN"
dig +short AAAA "$HOSTNAME_FQDN"
dig +short -x "$SERVER_IP"
dig +short MX "$DOMAIN"
dig +short CAA "$HOSTNAME_FQDN"
```

بررسی نام سیستم، resolve محلی، DNS عمومی و رکوردهای فعلی. CAA در دامنه والد نیز می‌تواند مؤثر باشد؛ در صورت خطای ACME آن را بررسی کن. MX صرفاً خوانده می‌شود و تغییر نمی‌کند.

## 3. تنظیم رکورد A (Modify در DNS عمومی)

در پنل DNS authoritative دامنه، رکورد A برای hostname جدید ایجاد کن؛ اگر CDN/proxy دارد، حالت DNS Only را انتخاب کن. نام نسبی را مطابق پنل وارد کن و از تکرار پسوند دامنه بپرهیز. AAAA فقط در صورت IPv6 عمومی فعال و تأییدشده ایجاد شود. قبل از تغییر، zone فعلی را export/ثبت کن.

| فیلد | مقدار پروژه فعلی |
|---|---|
| Type | A |
| Name | af-emails |
| FQDN | af-emails.azinforge.com |
| Value | 185.213.165.86 |
| AAAA / CAA | در بررسی اولیه رکوردی مشاهده نشد |
| DNS authoritative | ns1.f95.com / ns2.f95.com |

## 4. تنظیم hostname در DirectAdmin (Modify)

```bash
cp -a /etc/hosts /root/hosts.before-hostname
cp -a /usr/local/directadmin/conf/directadmin.conf /root/directadmin.conf.before-hostname
/usr/local/directadmin/scripts/hostname.sh "$HOSTNAME_FQDN"
```

دستورهای بکاپ بالا نمونه ایمن بازسازی‌شده برای تکرارند؛ اجرای اسکریپت `hostname.sh` در پروژه فعلی ثبت شده است. پیش از اجرا، راهنمای نسخه نصب‌شده و دسترسی کنسول را بررسی کن. تغییر hostname ممکن است با لایسنس یا سرویس‌ها تداخل ایجاد کند؛ در پروژه حاضر همین اتفاق رخ داد (مرحله 05).

فایل `/etc/hosts` باید نام جدید را به IP مناسب resolve کند، بدون حذف localhost یا سایر سطرهای ضروری. نمونه واقعی:

```hosts
185.213.165.86 af-emails.azinforge.com af-emails
```

```bash
hostnamectl
hostname -f
getent hosts "$HOSTNAME_FQDN"
exim -bP primary_hostname
systemctl is-active directadmin exim dovecot
```

## 5. تنظیم PTR (Modify توسط دارنده IP)

از ارائه‌دهنده VPS درخواست کن Reverse DNS مربوط به IP مقصد را به FQDN جدید تنظیم کند. ساخت PTR در zone معمول دامنه، جایگزین تنظیم reverse zone توسط دارنده IP نیست.

```bash
dig @8.8.8.8 +short -x "$SERVER_IP"
dig @8.8.8.8 +short A "$HOSTNAME_FQDN"
```

انتظار: IP به hostname و hostname به همان IP برگردد (Forward-confirmed reverse DNS). این شرط مفید برای SMTP است ولی به تنهایی تحویل ایمیل به Inbox را تضمین نمی‌کند.

## 6. نتیجه واقعی پروژه

- hostname اولیه سیستم `server-185-213-165-86`؛ نام قبلی DA: `server-185-213-165-86.da.direct`.
- hostname جدید `af-emails.azinforge.com` و نام کوتاه مشاهده‌شده `af-emails`.
- A و PTR دوطرفه: `185.213.165.86` ↔ `af-emails.azinforge.com`.
- `primary_hostname` در Exim برابر FQDN جدید است.
- DNS عمومی authoritative در CDN ایران‌سرور است؛ zone محلی سرور قدیمی با DNS عمومی یکسان نیست.
- هر دو NS در بررسی‌ها به IPهای `91.247.174.1` و `5.182.45.24` resolve شدند؛ پاسخ مستقیم DNS به IP اول از مقصد ناموفق و IP دوم موفق بود. اثر آن در ACME در مرحله 07 ثبت شده است.
- رکورد MX دامنه اصلی تغییر نکرد.

## 7. Rollback و Gate

در صورت اشکال، hostname قبلی، hosts و تنظیمات DA را با ابزار رسمی و بکاپ هماهنگ کن؛ PTR نیز باید توسط ارائه‌دهنده اصلاح شود. به‌خصوص در صورت خطای license، از restart/تغییر مکرر یا نصب مجدد خودداری کن. پیش از رفتن به TLS، FQDN و resolve و سلامت DA را بررسی کن.

- [x] A، PTR، hostname و hosts تنظیم شدند.
- [x] تطبیق Exim hostname.
- [ ] تأیید اصالت لایسنس (مرحله 05) برای محیط تولید.

مرجع: https://docs.directadmin.com/ (جستجوی hostname و server TLS certificate متناسب با نسخه).
