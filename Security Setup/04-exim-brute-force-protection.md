# مرحله ۴ — محافظت از Exim در برابر SMTP Brute Force

**سرور:** af-emails | **تاریخ اجرا:** 2026-12-13  
**سیستم عامل:** AlmaLinux 10.3 | **Exim:** 4.100.1 | **Fail2Ban:** 1.1.0 | **nftables:** 1.1.5

## ۴.۱ — بررسی اولیه

دستورات زیر فقط برای مشاهده وضعیت هستند:

```bash
exim -bV | head -10
exim -bP log_file_path
ls -lh /var/log/exim/
ls -l /etc/fail2ban/filter.d/exim*
systemctl is-active exim
```

- دستور اول: نسخه و قابلیت‌های Exim.
- دستور دوم: مسیر لاگ‌ها؛ `/var/log/exim/%slog`.
- دستور سوم: فایل‌های mainlog، rejectlog، paniclog و آرشیوها.
- دستور چهارم: فیلترهای موجود Fail2Ban.
- دستور پنجم: وضعیت سرویس Exim (active).

## ۴.۲ — بررسی و آزمون فیلتر پیش‌فرض

```bash
cat /etc/fail2ban/filter.d/exim.conf
cat /etc/fail2ban/filter.d/exim-common.conf
grep -iE 'authenticator failed|authentication failed|authentication failure' /var/log/exim/mainlog | tail -20
fail2ban-regex /var/log/exim/mainlog exim
fail2ban-regex /var/log/exim/mainlog-20261213 exim
```

دو دستور cat ساختار فیلترها را نمایش می‌دهند. grep نمونه‌های خطای احراز هویت را استخراج می‌کند. fail2ban-regex سازگاری فیلتر را بدون اعمال مسدودیت آزمایش می‌کند. نام فایل آرشیو مربوط به تاریخ اجراست و در آینده ممکن است متفاوت باشد.

| شاخص | لاگ جاری | آرشیو |
|---|---:|---:|
| خطوط بررسی‌شده | 336 | 13642 |
| تطابق فیلتر پیش‌فرض | 17 | 315 |
| خطاهای احراز هویت | 8 | 126 |
| سایر تطابق‌ها | 9 | 189 |

برای کاهش مسدودیت اشتباه سرورهای ایمیل طرف‌های تجاری، فقط الگوی خطای احراز هویت SMTP انتخاب شد.

### ۴.۲.۲ — ایجاد فیلتر اختصاصی

```bash
vim /etc/fail2ban/filter.d/exim-auth.conf
```

محتوای فایل:

```ini
[INCLUDES]
before = exim-common.conf

[Definition]
prefregex = ^%(__prefix_line)s<F-CONTENT>.+</F-CONTENT>$
failregex = ^\s?\w+ authenticator failed for%(host_info)s: 535 Incorrect authentication data(?: \(set_id=.*\)|: \d+ Time\(s\))?\s*$
ignoreregex =
```

فیلتر مستقل است و فایل اصلی exim.conf تغییر نمی‌کند. الگوی خطای 535 از فیلتر پیش‌فرض استخراج شده است.

```bash
fail2ban-regex /var/log/exim/mainlog exim-auth
fail2ban-regex /var/log/exim/mainlog-20261213 exim-auth
```

نتیجه: به ترتیب 8 و 126 تطابق؛ تمامی 134 تطابق احراز هویت قبلی حفظ و 198 تطابق غیرمرتبط حذف شدند. این اعداد شمار خطوط منطبق هستند، نه تعداد حملات مستقل.

## ۴.۳ — ایجاد Jail اختصاصی

```bash
vim /etc/fail2ban/jail.d/azin-exim.local
```

محتوای اعمال‌شده:

```ini
[exim-auth]
enabled = true
filter = exim-auth
backend = polling
logpath = /var/log/exim/mainlog
banaction = nftables-multiport
protocol = tcp
port = 25,465,587
maxretry = 10
findtime = 14400
bantime = 86400
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 604800
ignoreip = 127.0.0.1/8 ::1
usedns = no
```

| پارامتر | توضیح |
|---|---|
| enabled / filter | فعال کردن Jail و انتخاب فیلتر اختصاصی |
| backend / logpath | پایش فایل mainlog با polling، مستقل از backend پیش‌فرض systemd |
| banaction / protocol / port | مسدودسازی TCP روی پورت‌های 25، 465، 587 با nftables |
| maxretry / findtime | 10 خطای منطبق برای یک IP در 4 ساعت |
| bantime | 86400 ثانیه، معادل 24 ساعت |
| bantime.increment / factor / maxtime | افزایش مدت مسدودیت تکراری با سقف تنظیم‌شده 7 روز؛ factor پارامتر فرمول افزایش است |
| ignoreip | مستثنا کردن loopback |
| usedns | عدم تبدیل نام میزبان به IP |

**ملاحظه:** مسدودسازی پورت 25 ممکن است دریافت ایمیل از یک IP مشترک را نیز مختل کند. ضرورت SMTP AUTH روی این پورت باید در مرحله سخت‌گیری امنیتی بررسی شود. آستانه و بازه زمانی نیز با توجه به کاربران پشت NAT قابل بازنگری هستند.

```bash
fail2ban-client -t
```

نتیجه: `OK: configuration test is successful`.

## ۴.۴ — فعال‌سازی حفاظت Exim

```bash
fail2ban-client reload
fail2ban-client status
fail2ban-client status exim-auth
fail2ban-client status dovecot
nft list ruleset
tail -30 /var/log/fail2ban.log
```

- reload: اعمال تنظیمات جدید بدون restart سرویس ایمیل.
- status: بررسی دو Jail فعال dovecot و exim-auth.
- status اختصاصی: بررسی خطاها و IPهای مسدودشده هر Jail.
- nft: بررسی قوانین واقعی فایروال.
- tail: بررسی شروع Jail، backend و خطاهای احتمالی.

نتیجه: Jail جدید فعال شد، سه خطای احراز هویت شناسایی شدند، هیچ IP به آستانه نرسید و حفاظت Dovecot و مسدودیت قبلی آن برقرار ماند.

## ۴.۵ — آزمون نهایی

از آدرس رزروشده TEST-NET-1 استفاده شد تا کاربران واقعی مسدود نشوند:

```bash
fail2ban-client set exim-auth banip 192.0.2.123
fail2ban-client status exim-auth
nft list ruleset
fail2ban-client set exim-auth unbanip 192.0.2.123
fail2ban-client status exim-auth
nft list ruleset
systemctl is-active fail2ban exim dovecot
```

- banip: اعمال مسدودیت آزمایشی.
- nft: تأیید ایجاد مجموعه addr-set-exim-auth و قانون TCP روی پورت‌های 25، 465، 587.
- unbanip: حذف IP آزمایشی؛ خالی ماندن مجموعه پس از حذف طبیعی است.
- systemctl: تأیید فعال بودن هر سه سرویس.

### نتایج پذیرش

| آزمون | نتیجه |
|---|---|
| تشخیص خطای SMTP روی لاگ واقعی | موفق |
| مسدودسازی دستی و ایجاد قانون فایروال | موفق |
| رفع مسدودیت آزمایشی | موفق |
| حفظ حفاظت Dovecot | موفق |
| فعال بودن سرویس‌ها | موفق |
| ارسال و دریافت ایمیل خارجی | موفق، طبق تأیید کاربر |
| مسدودسازی خودکار مهاجم واقعی Exim | هنوز مشاهده نشده |

آزمون دستی، عملکرد اعمال قانون را تأیید می‌کند، نه رسیدن خودکار مهاجم به آستانه. تست ایمیل نیز عدم اختلال در زمان آزمون را نشان می‌دهد، نه نبود قطعی مشکلات آتی.

## نگهداری و عیب‌یابی

```bash
fail2ban-client status exim-auth
fail2ban-client get exim-auth bantime
nft list ruleset
tail -50 /var/log/fail2ban.log
journalctl -u fail2ban -n 50 --no-pager
```

برای رفع مسدودیت اشتباهی، پس از بررسی IP و احراز هویت کاربر، از `fail2ban-client set exim-auth unbanip IP_ADDRESS` استفاده شود (IP_ADDRESS با آدرس واقعی جایگزین شود).

## بازگشت به وضعیت پیشین

در صورت نیاز به توقف صرفاً حفاظت Exim، در `/etc/fail2ban/jail.d/azin-exim.local` مقدار `enabled = false` تنظیم شود. سپس:

```bash
fail2ban-client -t && fail2ban-client reload
fail2ban-client status
fail2ban-client status dovecot
nft list ruleset
```

در بازگشت از تغییرات، کل Fail2Ban یا nftables متوقف نشود؛ حفاظت Dovecot باید برقرار بماند. قبل از تغییرات بعدی از فایل‌های تنظیمات نسخه پشتیبان تهیه شود.

**وضعیت مرحله چهارم:** تکمیل عملیاتی با موارد پایش و بازنگری ثبت‌شده. مرحله بعد: محافظت SSH روی پورت 3031.
