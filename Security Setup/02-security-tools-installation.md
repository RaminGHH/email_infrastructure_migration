# مرحله ۲ ـ نصب ابزارهای امنیتی سرور ایمیل آذین فورج

**وضعیت:** تکمیل شده | **تاریخ اجرا:** 2026-12-13

**پیش‌نیاز:** اجرای دستورات با دسترسی root روی AlmaLinux 10.3.

## ۲.۱ ـ بررسی مخازن نرم‌افزاری

```bash
dnf repolist
```

نتیجه: مخازن appstream، baseos، crb، epel و extras فعال بودند. نیازی به نصب مجدد EPEL نبود.

## ۲.۲ ـ بررسی دسترسی به بسته‌های موردنیاز

```bash
dnf list --available fail2ban-server fail2ban-systemd nftables
```

## ۲.۳ ـ نصب بسته‌های امنیتی

```bash
dnf install fail2ban-server fail2ban-systemd nftables
```

پس از بررسی فهرست بسته‌ها، با وارد کردن `y` نصب تأیید شد. وابستگی‌های fail2ban-selinux و libnftnl نیز نصب شدند.

## ۲.۴ ـ بررسی صحت نصب

```bash
fail2ban-client --version
nft --version
getenforce
systemctl is-active fail2ban nftables
```

نتایج ثبت‌شده:

```text
Fail2Ban v1.1.0
nftables v1.1.5 (Commodore Bullmoose #6)
Disabled
inactive
inactive
```

## ۲.۵ ـ بررسی تنظیمات اولیه

```bash
nft list ruleset
ls -l /etc/fail2ban/
ls -l /etc/fail2ban/jail.d/
ls -l /etc/fail2ban/action.d/nftables*
fail2ban-client -t
```

نتایج ثبت‌شده:

- خروجی `nft list ruleset` خالی بود؛ در زمان بررسی هیچ قانون nftables قابل مشاهده نبود.
- فایل `00-systemd.conf` در مسیر `/etc/fail2ban/jail.d/` موجود بود.
- فایل‌های `nftables.conf`، `nftables-allports.conf` و `nftables-multiport.conf` موجود بودند.
- نتیجه تست تنظیمات:

```text
OK: configuration test is successful
```

## وضعیت پایان مرحله دوم

- نصب Fail2Ban و nftables تکمیل شده است.
- هیچ Jail اختصاصی برای Dovecot ایجاد نشده است.
- سرویس‌های Fail2Ban و nftables هنوز غیرفعال هستند.
- هیچ تغییری در پورت‌ها یا سیاست فایروال انجام نشده است.
- SELinux از قبل غیرفعال بوده و در این مرحله تغییر نکرده است.
- حفاظت خودکار در برابر حملات هنوز عملیاتی نیست؛ فعال‌سازی و آزمون آن در مرحله سوم انجام خواهد شد.
