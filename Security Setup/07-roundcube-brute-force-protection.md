# مرحله ۷ — محافظت از Webmail و Roundcube

**پروژه:** ایمن‌سازی سرور ایمیل آذین فورج  
**تاریخ:** ۱۳ دسامبر ۲۰۲۶  
**وضعیت:** تکمیل و تأیید کاربر؛ محدودیت‌های آزمون در انتهای سند ثبت شده‌اند.

## ۷.۱ — شناسایی نسخه، مسیر نصب و لاگ‌ها

```bash
da build versions | grep -i roundcube
ls -ld /var/www/html/roundcube
ls -ld /var/www/webapps/roundcube*
ls -lh /var/log/roundcube/
ls -lh /var/www/html/roundcube/logs/
da config | grep -i roundcube
ls -l /etc/fail2ban/filter.d/roundcube*
```

- نسخه نصب‌شده Roundcube و نسخه اعلام‌شده CustomBuild: 1.7.6.
- مسیر نصب در زمان اجرا: `/var/www/webapps/roundcubemail-1.7.6-sZBI`؛ ممکن است پس از ارتقا تغییر کند.
- مسیر لاگ: `/var/log/roundcube/`؛ مسیر قدیمی logs در public_html وجود نداشت.
- فیلتر `roundcube-auth.conf` موجود بود.
- خطای مستقل imapsync درباره نبود ماژول Perl با نام `Encode::IMAPUTF7` مشاهده شد؛ در این مرحله اصلاح نشد.

## ۷.۲ — آزمایش فیلتر اولیه

```bash
cat /etc/fail2ban/filter.d/roundcube-auth.conf
grep -iE 'login failed|authentication failed|authentication failure|failed login|invalid credentials' /var/log/roundcube/errors.log-* | tail -15
fail2ban-regex /var/log/roundcube/errors.log-20261206 roundcube-auth
fail2ban-regex /var/log/roundcube/errors.log-20261213 roundcube-auth
grep -nE 'log_driver|log_dir|log_logins|log_session|proxy_whitelist' /var/www/webapps/roundcubemail-1.7.6-sZBI/config/config.inc.php
```

| لاگ | خطوط | تطابق |
|---|---:|---:|
| آرشیو اول | 64 | 61 |
| آرشیو دوم | 8 | 2 |

فیلتر اولیه سازگار بود، ولی errors.log شامل خطاهای احراز هویت ناشی از بازخوانی نشست نیز بود؛ برای کاهش احتمال مسدودسازی اشتباه، لاگ اختصاصی ورود انتخاب شد.

### ۷.۲.۱ — فعال‌سازی لاگ اختصاصی

قبل از تغییر، نسخه پشتیبان از فایل تنظیمات خارج از مسیر وب تهیه شود و دسترسی آن محدود بماند. اجرای دستور پشتیبان‌گیری در خروجی‌های دریافتی مستقلاً تأیید نشده است.

```bash
cp -a /var/www/webapps/roundcubemail-1.7.6-sZBI/config/config.inc.php /root/roundcube-config-backup-$(date +%Y%m%d-%H%M%S).php
vim /var/www/webapps/roundcubemail-1.7.6-sZBI/config/config.inc.php
```

تنظیم اضافه‌شده در فایل PHP:

```php
$config['log_logins'] = true;
```

```bash
php -l /var/www/webapps/roundcubemail-1.7.6-sZBI/config/config.inc.php
grep -nE 'log_logins|log_driver|log_dir|log_file_ext' /var/www/webapps/roundcubemail-1.7.6-sZBI/config/config.inc.php
grep -nE 'log_logins|log_driver|log_dir|log_file_ext' /var/www/webapps/roundcubemail-1.7.6-sZBI/config/defaults.inc.php
ls -ld /var/log/roundcube/
```

نتیجه PHP lint: بدون خطای نگارشی. مسیر لاگ در تنظیم اختصاصی `/var/log/roundcube/` و گزینه `log_logins=true` تأیید شد. فایل پیش‌فرض تغییر نکرد. مالک پوشه webapps:webapps و مجوز 755 بود.

### ۷.۲.۲ تا ۷.۲.۵ — آزمون ثبت ورود و چرخش لاگ

```bash
watch -n 1 'ls -lh /var/log/roundcube/'
# خروج از watch با Ctrl+C
ls -lh /var/log/roundcube/
tail -10 /var/log/roundcube/userlogins.log
tail -10 /var/log/roundcube/errors.log
fail2ban-regex /var/log/roundcube/userlogins.log roundcube-auth --print-all-matched
grep -R -n 'roundcube' /etc/logrotate.d/
cat /etc/logrotate.d/webapps
cat /etc/logrotate.conf
```

ورود مستقیم در مرورگر خصوصی با یک رمز اشتباه و سپس رمز صحیح آزمایش شد. نتیجه نهایی: `Lines: 2 lines, 0 ignored, 1 matched, 1 missed`. ورود موفق شمارش نشد. IP واقعی اتصال به تأیید کاربر رسید؛ اطلاعات شخصی در این سند درج نشده است.

قانون `/var/log/roundcube/*.log` فایل جدید را نیز پوشش می‌دهد. تنظیمات عمومی: `weekly`، `rotate 4`، `create`، `dateext`؛ فشرده‌سازی در تنظیم عمومی فعال نیست. قانون اختصاصی `missingok` و `su webapps webapps` دارد. اجرای عملی چرخش لاگ هنوز مستقل آزمایش نشده است.

## ۷.۳ — ایجاد Jail اختصاصی

```bash
vim /etc/fail2ban/jail.d/azin-roundcube.local
```

```ini
[roundcube-auth]
enabled = true
filter = roundcube-auth
backend = polling
logpath = /var/log/roundcube/userlogins.log
banaction = nftables-multiport
protocol = tcp
port = 80,443
maxretry = 10
findtime = 3600
bantime = 3600
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 604800
ignoreip = 127.0.0.1/8 ::1
usedns = no
```

- شمارش ۱۰ خطای منطبق برای هر IP در یک ساعت؛ مسدودسازی اولیه یک ساعت، با افزایش در تکرار تا سقف تنظیم‌شده هفت روز.
- polling فایل متنی را بررسی می‌کند؛ nftables-multiport دسترسی به پورت‌های وب را برای IP مسدودشده محدود می‌کند، نه فقط مسیر Roundcube.
- IPهای مشترک سازمانی ممکن است باعث مسدودسازی اشتباه چند کاربر شوند؛ IP پراکسی و مسیر واقعی بسته‌ها باید در صورت استفاده از پراکسی بررسی شوند.

```bash
fail2ban-client -t
```

نتیجه: `OK: configuration test is successful`.

## ۷.۴ — فعال‌سازی

```bash
fail2ban-client reload
fail2ban-client status
fail2ban-client status roundcube-auth
fail2ban-client status dovecot
fail2ban-client status exim-auth
fail2ban-client status sshd
tail -30 /var/log/fail2ban.log
systemctl is-active fail2ban httpd directadmin sshd exim dovecot
```

چهار Jail فعال شدند: dovecot، exim-auth، roundcube-auth، sshd. یک خطای واقعی آزمایشی در Roundcube شناسایی شد. تمام شش سرویس active بودند. نیازی به Restart سرویس‌های وب نبود.

## ۷.۵ — آزمون نهایی و پذیرش

```bash
fail2ban-client set roundcube-auth banip 192.0.2.123
fail2ban-client status roundcube-auth
nft list ruleset
fail2ban-client set roundcube-auth unbanip 192.0.2.123
fail2ban-client status roundcube-auth
nft list ruleset
systemctl is-active fail2ban httpd directadmin sshd exim dovecot
```

IP آزمایشی از محدوده رزروشده مستندات انتخاب شد. اضافه و حذف IP هر دو خروجی `1` داشتند. مجموعه `addr-set-roundcube-auth` و قانون TCP روی پورت‌های 80 و 443 مشاهده شد. پس از رفع مسدودیت، مجموعه خالی و هر شش سرویس فعال بودند. حفاظت قبلی Dovecot نیز حفظ شد. کاربر ورود، ارسال و دریافت Webmail و IP واقعی ثبت‌شده را تأیید کرد.

## نگهداری و بازگشت

```bash
fail2ban-client status roundcube-auth
tail -50 /var/log/fail2ban.log
# رفع مسدودیت یک IP مجاز، با جایگزینی مقدار واقعی:
fail2ban-client set roundcube-auth unbanip CLIENT_IP
# توقف موقت فقط همین Jail در صورت اختلال:
fail2ban-client stop roundcube-auth
```

برای غیرفعال‌سازی ماندگار، `enabled = false` را فقط در فایل `azin-roundcube.local` قرار دهید و پس از موفقیت `fail2ban-client -t`، دستور `fail2ban-client reload` را اجرا کنید. در صورت نیاز به بازگردانی تنظیم Roundcube، تنها گزینه اضافه‌شده `log_logins` را به مقدار قبلی بازگردانید یا از نسخه پشتیبان معتبر همان نصب استفاده کنید؛ سپس PHP lint و Webmail را آزمایش کنید. از بازگردانی کورکورانه فایل پشتیبان نسخه قدیمی پس از ارتقا خودداری شود.

## محدودیت‌ها و موارد باز

- رسیدن یک مهاجم واقعی Roundcube به آستانه و مسدودسازی خودکار هنوز مشاهده نشده؛ تشخیص ورود ناموفق و اعمال قانون دستی جداگانه تأیید شده‌اند.
- آزمون واقعی اتصال از IP رزروشده انجام نشده؛ وجود قانون کرنل و حذف آن تأیید شده است.
- ماندگاری `log_logins` پس از ارتقای CustomBuild و عملکرد چرخش لاگ باید بررسی شود.
- حفاظت BFM داخلی DirectAdmin همچنان فعال است؛ ممکن است گزارش‌های errors.log را مستقل از Jail جدید تحلیل کند.
- فایروال جامع با سیاست محدودسازی عمومی هنوز در برنامه مرحله ۹ قرار دارد.
