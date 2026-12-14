# مرحله ۶ — ایمن‌سازی DirectAdmin

سرور ایمیل آذین فورج | تاریخ: 2026-12-13

## ۶.۱ — بررسی اولیه

```bash
systemctl is-active directadmin
da config | grep -E '^(bruteforce|brutecount|brute_dos_count|brute_force_time_limit|brute_force_log_scanner|clear_blacklist_ip_time|clear_brute_log_time|clear_brute_log_entry_time|ip_brutecount|user_brutecount|exempt_local_block|hide_brute_force_notifications)='
ls -lh /var/log/directadmin/
find /etc/fail2ban/filter.d/ -iname '*directadmin*'
ls -l /usr/local/directadmin/scripts/custom/ | grep -Ei 'brute|block|firewall'
```

به ترتیب: وضعیت سرویس، تنظیمات مؤثر BFM، مسیر لاگ‌ها، وجود فیلتر Fail2Ban، و بررسی اسکریپت‌های احتمالی اتصال به فایروال. سرویس فعال بود؛ فیلتر موجود بود؛ اسکریپت مرتبط در خروجی مشاهده نشد.

## ۶.۲ — آزمایش فیلتر و بررسی فایل‌های BFM

```bash
da config | grep -E '^(clear_blacklist_ip_time|unblock_brute_ip_time|include_directadmin_port_in_brute_firewall|brute_force_notifications_email_only)='
cat /etc/fail2ban/filter.d/directadmin.conf
tail -20 /var/log/directadmin/login.log
fail2ban-regex /var/log/directadmin/login.log directadmin
fail2ban-regex /var/log/directadmin/login.log-20261206 directadmin
wc -l /usr/local/directadmin/data/admin/ip_blacklist
ls -ld /usr/local/directadmin/data/admin/{ip_access,ip_blacklist,ip_whitelist,brute*} 2>/dev/null
```

به ترتیب: پارامترهای تکمیلی، الگوی فیلتر، نمونه لاگ، دو آزمایش تطابق، بررسی فهرست سیاه و فایل‌های مرتبط. نتیجه: ۳ خط جاری و ۲۸ خط آرشیوی بررسی شدند؛ هیچ تطابقی مشاهده نشد. تاریخ‌ها شناسایی شدند. فایل ip_blacklist وجود نداشت؛ فایل‌های brute.conf، brute_ip.data، brute_user.data و brute_log_entries.list موجود بودند. نبود تطابق به تنهایی ناسازگاری فیلتر را اثبات نمی‌کند. مدیر سرور اعلام کرد ورودهای مشاهده‌شده متعلق به خودش بوده‌اند. هیچ IP یا پورت مدیریتی در این مستند ثبت نشده است.

## ۶.۳ — انتخاب روش حفاظت

BFM و Log Scanner داخلی فعال باقی بمانند. Jail مستقل DirectAdmin ایجاد نشد. مسدودسازی در سطح nftables برای پنل تأیید نشده است؛ محدودسازی دسترسی مدیریتی در مرحله فایروال جامع بررسی شود.

## ۶.۴ — اصلاح تنظیمات

مسیر پنل: Admin Level → Admin Settings → Security Settings.

| پارامتر | قبل | بعد |
|---|---:|---:|
| clear_blacklist_ip_time (دقیقه) | 86400 | 1440 |
| unblock_brute_ip_time (دقیقه) | 86400 | 10080 |
| enforce_difficult_passwords | نامشخص | 1 |

سایر تنظیمات نهایی تأییدشده:

```ini
bruteforce=1
brutecount=10
brute_dos_count=100
brute_force_time_limit=1200
brute_force_log_scanner=1
clear_blacklist_ip_time=1440
unblock_brute_ip_time=10080
ip_brutecount=20
user_brutecount=30
enforce_difficult_passwords=1
```

مقادیر بر اساس خروجی واقعی سرور ثبت شده‌اند. مدت رفع مسدودیت Log Scanner به معنی تأیید اعمال قانون فایروال نیست.

## ۶.۵ — احراز هویت دومرحله‌ای

به درخواست مدیر سرور، فعال‌سازی 2FA برای حساب مدیریتی از برنامه حذف شد. قابلیت عمومی twostep_auth=1 و twostep_auth_trust_days=30 مشاهده شد؛ فعال بودن آن برای حساب خاص تأیید نشده است و تغییری در آن انجام نشد.

## ۶.۶ — کنترل نهایی

```bash
systemctl is-active directadmin fail2ban sshd exim dovecot
fail2ban-client status
da config | grep -E '^(bruteforce|brutecount|brute_dos_count|brute_force_time_limit|brute_force_log_scanner|clear_blacklist_ip_time|unblock_brute_ip_time|ip_brutecount|user_brutecount|enforce_difficult_passwords)='
tail -20 /var/log/directadmin/error.log
```

به ترتیب: بررسی سرویس‌ها، Jailهای فعال، تأیید پارامترها، بررسی خطاهای جاری.

نتیجه: هر پنج سرویس active؛ سه Jail شامل dovecot، exim-auth و sshd؛ مقادیر مطابق جدول؛ لاگ خطای جاری بدون خروجی. آزمون ورود مجدد پنل و مسدودسازی داخلی عملاً گزارش نشده‌اند. تکمیل پیکربندی تأیید شده است، نه آزمون کامل مسدودسازی. آزمون را با حفظ نشست مدیریتی و دسترسی اضطراری انجام دهید؛ عمداً حساب یا IP مدیریتی را مسدود نکنید.

## بازگشت تنظیمات

در صورت نیاز، از همان صفحه Security Settings مقادیر ثبت‌شده قبلی را بازگردانید. وضعیت اولیه الزام رمز قوی نامشخص است؛ بدون بررسی نسخه پشتیبان آن را تغییر ندهید. فایل‌های داخلی BFM را حذف یا دستی ایجاد نکنید. هیچ Jail جدیدی برای DirectAdmin ایجاد نشده است.

مرجع: https://docs.directadmin.com/directadmin/general-usage/securing-with-bfm.html
