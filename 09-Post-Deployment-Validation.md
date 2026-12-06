# 09 – اعتبارسنجی نهایی زیرساخت مقصد

**تاریخ:** 2026-12-01  
**وضعیت:** زیرساخت و TLS تأیید شده؛ Production Ready هنوز خیر.

## 1. هدف

تکرار یک مجموعه تست Read-only بعد از reboot، تغییر دیسک، hostname، TLS یا تنظیمات پنل؛ خروجی را به عنوان evidence ذخیره کن. متغیرهای README را تعریف کن. دستورات شبکه فقط اتصال آزمایشی ایجاد می‌کنند و ایمیل ارسال نمی‌کنند.

## 2. Service Health

```bash
systemctl is-active directadmin exim dovecot httpd pure-ftpd pure-certd crond
systemctl --failed --no-pager
```

نتیجه واقعی: هر 7 سرویس `active`؛ `0 loaded units listed.`. PHP-FPM83 در بررسی پیشین فعال بود اما در خروجی آخر این فهرست قرار نداشت.

## 3. Disk & Quota

```bash
df -h / /home
lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS
cat /etc/fstab
findmnt /home
xfs_quota -x -c 'state' /home
da config-get quota_partition
```

| فایل‌سیستم واقعی | Size | Used | Avail | Use% |
|---|---:|---:|---:|---:|
| /dev/sda4 → / | 79G | 5.3G | 74G | 7% |
| /dev/sdb1 → /home | 420G | 8.1G | 412G | 2% |

UUID home برابر `5ea964f7-7a39-4573-84f2-2ad3063d3beb`؛ مطابق fstab و mount. User و Project Quota هر دو Accounting/Enforcement ON، Group OFF. جابه‌جایی نام دیسک مشکلی ایجاد نکرد. با داده 176 GiB مبدأ، تخمین مصرف پس از انتقال حدود 44% است، بدون درنظر گرفتن رشد داده و نسخه پشتیبان اضافی.

## 4. Network & Hostname

```bash
hostname -f
dig +short A "$HOSTNAME_FQDN"
dig +short -x "$SERVER_IP"
ss -lntp | grep -E ':(25|110|143|465|587|993|995|2222)\b'
```

همه پورت‌های بالا listen؛ A/PTR دوطرفه صحیح. Exim و Dovecot روی 0.0.0.0 و [::] listen مشاهده شدند. وجود listen معادل دسترسی بیرونی نیست؛ TLS و TCP به طور جداگانه آزمایش شدند. نتیجه شبکه در [مرحله 06](06-Network-and-Firewall.md) آمده است.

## 5. SSL Acceptance

```bash
openssl x509 -in /usr/local/directadmin/conf/cacert.pem \
  -noout -subject -issuer -dates -ext subjectAltName
curl -I --connect-timeout 10 "https://${HOSTNAME_FQDN}:2222/"
da config-get acme_server_cert_enabled
da config-get acme_server_cert_provider
da config-get acme_server_cert_dns_provider
da config-get acme_server_cert_account
```

برای تک‌تک پورت‌ها دستورهای openssl مرحله 07 را اجرا کن؛ باید verify code صفر باشد.

| پورت | سرویس | نتیجه واقعی اعتبار TLS |
|---:|---|---|
| 25 | SMTP STARTTLS | 0 (ok) |
| 443 | HTTPS | 0 (ok) |
| 465 | SMTPS | 0 (ok) |
| 587 | SMTP submission STARTTLS | 0 (ok) |
| 993 | IMAPS | 0 (ok) |
| 995 | POP3S | 0 (ok) |
| 2222 | DirectAdmin | 0 (ok) |

گواهینامه Let's Encrypt YE2، CN/SAN `af-emails.azinforge.com`، انقضا `2027-03-01 04:53:40 UTC`. DA HTTP/2 302 به `/evo/` بدون `-k`. تنظیمات renewal `1 / letsencrypt / acmedns / it@azinforge.com`. نخستین تمدید خودکار زمان‌بندی‌شده هنوز در لاگ مشاهده نشده است. این آزمون‌ها روی مقصد/loopback انجام شده‌اند؛ تست خارجی TLS و تحویل ایمیل هنوز لازم است.

## 6. جدول پذیرش

| بررسی | وضعیت |
|---|---|
| Disk mount / quota | PASS |
| Hostname / A / PTR | PASS |
| Service active / failed units | PASS |
| SSL/TLS 7 پورت | PASS |
| DNS-01 staging + صدور production | PASS |
| تمدید زمان‌بندی‌شده | CONFIGURED / NOT YET OBSERVED |
| SMTP TCP برخی مبادی | PARTIAL |
| تحویل واقعی خارجی | NOT TESTED |
| Mailbox/Auth/Quota limit | NOT TESTED |
| DirectAdmin license/update trust | OPEN RISK |
| SELinux enforcing | OPEN RISK |
| Backup مستقل مبدأ | NOT VERIFIED |
| MX Cutover | NOT PERFORMED |

## 7. اقدام در صورت خطا

اگر سرویس inactive یا UUID اشتباه است، ساخت User و مهاجرت را متوقف کن و به مستند مربوطه برگرد. اگر TLS خطا دارد، cert/chain/SAN و سرویس را بررسی کن؛ با `-k` خطا را پنهان نکن. اگر SMTP خارجی شکست خورد، با capture و ارائه‌دهنده بررسی کن. برای این مرحله خواندنی rollback لازم نیست.

**Gate:** ادامه تست آزمایشی با مجوز امکان‌پذیر است؛ انتقال اطلاعات واقعی تنها پس از رفع موارد README.
