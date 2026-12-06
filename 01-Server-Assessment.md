# 01 – بررسی اولیه سرور مقصد (Server Assessment)

**فاز:** 02 – Destination Preparation | **تاریخ ثبت:** 2026-12-01  
**وضعیت:** بررسی انجام شده؛ امنیت و اصالت نصب همچنان نیازمند تأیید است.

## 1. هدف و پیش‌نیاز

ثبت وضعیت اولیه قبل از تغییر دیسک، hostname یا سرویس‌ها. نیاز به دسترسی مدیریتی مجاز، کنسول VPS برای بازیابی و اطلاعات ارائه‌دهنده داریم. مقادیر عمومی در [README](00-README.md) تعریف شده‌اند. این دستورها برای یک سیستم Linux با systemd و DirectAdmin نصب‌شده‌اند.

## 2. مراحل بررسی (Read-only)

از سیستم مدیر سرور:

```bash
ssh -p "$SSH_PORT" "root@$SERVER_IP"
```

اتصال به سرور مقصد؛ ابتدا fingerprint کلید SSH را با ارائه‌دهنده تطبیق بده. متغیرهای shell محلی لزوماً به نشست SSH منتقل نمی‌شوند؛ در مقصد دوباره تعریف شوند.

```bash
cat /etc/os-release
uname -r
hostnamectl
lscpu
free -h
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS
df -hT
getenforce
ip -br address
ip route
```

| دستور | کاربرد |
|---|---|
| os-release / uname | نسخه سیستم‌عامل و کرنل |
| hostnamectl | hostname فعلی و اطلاعات سیستم |
| lscpu / free | CPU و RAM |
| lsblk / df | دیسک‌ها و مصرف واقعی فایل‌سیستم |
| getenforce | وضعیت SELinux |
| ip | آدرس‌ها و مسیر پیش‌فرض |

```bash
da version
exim -bV
dovecot --version
rsync --version
/usr/local/bin/lego --version
systemctl is-active directadmin exim dovecot httpd pure-ftpd pure-certd crond
systemctl --failed --no-pager
```

دستورهای پیشنهادی برای شناسایی نسخه‌ها و وضعیت سرویس. `da version` یا `da --help` را متناسب با نسخه نصب‌شده بررسی کن؛ در صورت خرابی DirectAdmin به مرحله 05 برو. فعال بودن سرویس به معنی سلامت امنیتی یا کارکرد کامل نیست.

## 3. نتایج واقعی پروژه

| پارامتر | نتیجه |
|---|---|
| IP / SSH | 185.213.165.86 / 3031، root |
| OS | AlmaLinux 10.3 |
| RAM | حدود 7.7 GiB |
| DirectAdmin | 1.713، نصب ارائه‌دهنده، «shared license» |
| Exim | 4.100.1 |
| Dovecot / Pigeonhole | 2.4.5 / 2.4.5 |
| LEGO | 5.5.2 |
| Hostname اولیه | server-185-213-165-86؛ نام DA: server-185-213-165-86.da.direct |
| Hostname نهایی | af-emails.azinforge.com |
| دیسک‌ها | 80 GiB سیستم، 420 GiB اختصاصی home |
| SELinux | Permissive در وضعیت ثبت‌شده؛ پیش‌تر Enforcing گزارش شده بود |
| سرویس‌ها | directadmin, exim, dovecot, httpd, php-fpm83, pure-ftpd, pure-certd, crond فعال در بررسی قبلی |
| CPU / نسخه دقیق کرنل و rsync مقصد | عدد/نسخه نهایی در شواهد موجود ثبت نشده |

## 4. تصمیم‌ها و هشدارها

- سیستم‌عامل، DirectAdmin و سرویس‌ها از قبل نصب بودند؛ نصب مجدد انجام نشد.
- تغییر SELinux به Permissive به عنوان دستور استاندارد این راهنما توصیه نمی‌شود. ابتدا منشأ وضعیت فعلی را بررسی و سپس در محیط آزمایشی policy سازگار را تأیید کن. Enforcing بدون آزمون نیز ممکن است سرویس را مختل کند.
- به‌روزرسانی DA تا تعیین اصالت نصب و لایسنس انجام نشود. بررسی دقیق در [مرحله 05](05-DirectAdmin-Health-and-License.md).
- قبل از تغییرات دیسک، بکاپ/کنسول بازیابی و تطبیق شماره سریال دیسک لازم است.

## 5. خروج از مرحله

- [x] SSH و هویت مقصد شناخته شد.
- [x] سیستم‌عامل، ظرفیت دیسک و سرویس‌ها بررسی شدند.
- [ ] نسخه‌های ثبت‌نشده و وضعیت نهایی امنیت/SELinux تأیید شوند.
- [ ] منشأ و اعتبار نصب DirectAdmin تأیید شود (Gate تولید).
