# مرحله ۵ — محافظت از SSH در برابر Brute Force

سرور ایمیل آذین فورج | تاریخ: 2026-12-13

## ۵.۱ — بررسی اولیه

```bash
sshd -V 2>&1
systemctl is-active sshd
sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|maxsessions|logingracetime|kbdinteractiveauthentication|permitemptypasswords|usepam|loglevel) '
journalctl -u sshd -n 30 --no-pager
ls -l /etc/fail2ban/filter.d/sshd.conf
```

به ترتیب: نسخه، وضعیت سرویس، تنظیمات مؤثر، رویدادهای اخیر و وجود فیلتر استاندارد.
نسخه مشاهده‌شده OpenSSH 9.9p1 و Fail2Ban 1.1.0 است. ورود Root و ورود با رمز عبور فعال بودند؛ این تنظیمات در این مرحله تغییر نکردند. سخت‌گیری احراز هویت پس از آزمون کلید و مسیر بازیابی انجام شود.

## ۵.۲ — آزمایش فیلتر

```bash
grep -nE '^(_daemon|journalmatch|mode|prefregex)' /etc/fail2ban/filter.d/sshd.conf
fail2ban-regex systemd-journal sshd
journalctl -u sshd --since '7 days ago' --no-pager | grep -iE 'Failed password|Invalid user|authentication failure|maximum authentication attempts' | tail -30
journalctl -u sshd --since '7 days ago' --no-pager | grep -iE 'Accepted password|Accepted publickey' | tail -20
ss -lntp | grep sshd
```

به ترتیب: بررسی پشتیبانی از sshd-session، آزمایش الگو، بررسی خطاها، بررسی ورودهای موفق و تأیید پورت واقعی. نتیجه تست: ۱۸۲ خط، ۱ خط منطبق قابل شمارش، ۸۱ نادیده گرفته‌شده، ۱۰۰ نامنطبق. فیلتر پیش‌فرض حفظ شد. IP مدیریتی و پورت واقعی عمداً در این مستند ثبت نشده‌اند.

## ۵.۳ — ایجاد Jail

قبل از تغییر، یک نسخه پشتیبان از تنظیمات نگه دارید (پیشنهاد برای اجرای مجدد):

```bash
cp -a /etc/fail2ban /root/fail2ban-backup-$(date +%Y%m%d-%H%M%S)
vim /etc/fail2ban/jail.d/azin-ssh.local
```

محتوای فایل (SSH_PORT را با پورت واقعی جایگزین کنید؛ عین placeholder را وارد نکنید):

```ini
[sshd]
enabled = true
filter = sshd[mode=normal]
backend = systemd
banaction = nftables-multiport
protocol = tcp
port = SSH_PORT
maxretry = 5
findtime = 3600
bantime = 86400
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 604800
ignoreip = 127.0.0.1/8 ::1
usedns = no
```

۵ خطا در یک ساعت؛ مسدودسازی اولیه ۲۴ ساعت و افزایش تکرارشونده تا سقف تنظیم‌شده ۷ روز. در صورت وجود IP مدیریتی ثابت و اختصاصی مورد اعتماد، می‌توان آن را به ignoreip افزود. نشست فعلی و کنسول اضطراری را در دسترس نگه دارید.

```bash
fail2ban-client -t
```

آزمون صحت تنظیمات؛ خروجی ثبت‌شده: OK: configuration test is successful.

## ۵.۴ — فعال‌سازی حفاظت

```bash
fail2ban-client reload
fail2ban-client status
fail2ban-client status sshd
fail2ban-client status dovecot
fail2ban-client status exim-auth
tail -30 /var/log/fail2ban.log
systemctl is-active fail2ban sshd exim dovecot
```

به ترتیب: اعمال تنظیمات، بررسی Jailها، بررسی وضعیت SSH و دو سرویس ایمیل، بررسی لاگ فعال‌سازی، بررسی فعال بودن سرویس‌ها. خروجی ثبت‌شده: سه Jail فعال (dovecot، exim-auth، sshd)، هر چهار سرویس active و حفاظت قبلی برقرار. SSH هنگام فعال‌سازی صفر خطا و صفر مسدودیت داشت.

## ۵.۵ — آزمون نهایی

```bash
fail2ban-client set sshd banip 192.0.2.123
fail2ban-client status sshd
nft list ruleset
fail2ban-client set sshd unbanip 192.0.2.123
fail2ban-client status sshd
nft list ruleset
systemctl is-active fail2ban sshd exim dovecot
```

IP رزروشده آزمایشی، بدون مسدودسازی کاربر واقعی. بررسی وجود مجموعه addr-set-sshd و تطابق قانون با پورت واقعی؛ سپس حذف IP آزمایشی و بررسی تداوم سرویس‌ها. در حالی که نشست فعلی باز است یک اتصال جدید SSH برقرار شود.

نتیجه: کاربر مرحله ۵.۵ را با پیام «ok» تأیید کرده است؛ خروجی خام آزمایش ارائه نشده و مستقلاً بررسی نشده است. مسدودسازی خودکار یک مهاجم واقعی در SSH نیز هنوز مستند نشده است.

## بازگشت اضطراری و نگهداری

از کنسول یا نشست در دسترس، برای توقف موقت تنها Jail مربوط به SSH:

```bash
fail2ban-client stop sshd
```

برای غیرفعال‌سازی پایدار، enabled = false را در فایل azin-ssh.local تنظیم کرده، ابتدا fail2ban-client -t و سپس fail2ban-client reload اجرا کنید. برای رفع مسدودیت یک IP مجاز، از دستور fail2ban-client set sshd unbanip IP_ADDRESS با IP واقعی استفاده کنید.

حفاظت Dovecot و Exim باید برقرار بماند. این مرحله جایگزین سخت‌گیری تنظیمات SSH یا فایروال جامع نیست.
