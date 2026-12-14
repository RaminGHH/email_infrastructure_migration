# مرحله ۳ ـ محافظت از Dovecot در برابر Brute Force

**سرور:** af-emails | **سیستم‌عامل:** AlmaLinux 10.3 | **DirectAdmin:** 1.714 | **Dovecot:** 2.4.5 | **Fail2Ban:** 1.1.0

**وضعیت:** تکمیل و تأیید عملیاتی ـ ۱۳ دسامبر ۲۰۲۶

## ۳.۱ ـ بررسی فیلتر و منبع لاگ

```bash
cat /etc/fail2ban/jail.d/00-systemd.conf
cat /etc/fail2ban/filter.d/dovecot.conf
dovecot --version
```

نتیجه: backend از نوع systemd و journalmatch برابر `_SYSTEMD_UNIT=dovecot.service` است. فیلتر اولیه با قالب جدید لاگ سازگار نبود.

## ۳.۲ ـ آزمایش فیلتر

```bash
journalctl -u dovecot --since "7 days ago" --no-pager | grep -F '1.13.79.149' | tail -10
fail2ban-regex systemd-journal dovecot
```

نتیجه اولیه: 59835 خط بررسی شد و هیچ خطی منطبق نبود. فرمت جدید شامل `Login aborted` و `(auth_failed)` است.

### ۳.۲.۱ ـ پشتیبان‌گیری و اصلاح فیلتر

```bash
cp -a /etc/fail2ban /root/fail2ban-backup-$(date +%Y%m%d-%H%M%S)
vim /etc/fail2ban/filter.d/dovecot.local
```

محتوای فایل:

```ini
[Definition]

failregex = %(known/failregex)s
            ^Login aborted: Connection closed \(auth failed, \d+ attempts? in \d+ secs?\) \(auth_failed\): user=<[^>]*>, method=\S+, rip=<ADDR>, lip=\S+.*$
```

```bash
fail2ban-regex systemd-journal dovecot
```

نتیجه: 7352 خط منطبق از 59842 خط. این تعداد به معنی تعداد حملات مستقل نیست. فیلتر فایل اصلی تغییر نکرده است. پس از ارتقای Dovecot یا Fail2Ban، تست فیلتر تکرار شود.

## ۳.۳ ـ ایجاد Jail اختصاصی

```bash
vim /etc/fail2ban/jail.d/azin-mail.local
```

```ini
[dovecot]
enabled = true
filter = dovecot
backend = systemd

banaction = nftables-multiport
protocol = tcp
port = 110,143,993,995,4190

maxretry = 10
findtime = 14400
bantime = 86400

bantime.increment = true
bantime.factor = 2
bantime.maxtime = 604800

ignoreip = 127.0.0.1/8 ::1
```

آستانه: ۱۰ خطای منطبق در ۴ ساعت؛ مسدودسازی اولیه ۲۴ ساعت و افزایش مدت برای موارد تکراری تا سقف ۷ روز. بازه ۴ ساعت به دلیل فاصله حدود ۱۵ دقیقه بین تلاش‌های مشاهده‌شده انتخاب شد. IPهای محلی مستثنا هستند؛ برای کاربران دارای IP عمومی مشترک، احتمال مسدودسازی اشتباه بررسی شود.

```bash
fail2ban-client -t
```

نتیجه: `OK: configuration test is successful`.

## ۳.۴ ـ فعال‌سازی و بررسی

```bash
systemctl enable --now fail2ban
systemctl status fail2ban --no-pager
fail2ban-client status
fail2ban-client status dovecot
nft list ruleset
```

نتیجه گزارش‌شده: یک Jail فعال (dovecot)، ۱۹ خطای ثبت‌شده، ۳ خطای در حال پیگیری و یک IP مسدودشده (`1.13.79.149`). قانون واقعی nftables:

```text
table inet f2b-table {
        set addr-set-dovecot {
                type ipv4_addr
                elements = { 1.13.79.149 }
        }
        chain f2b-chain {
                type filter hook input priority filter - 1; policy accept;
                tcp dport { 110, 143, 993, 995, 4190 } ip saddr @addr-set-dovecot reject with icmp port-unreachable
        }
}
```

نیازی به فعال‌سازی مستقل nftables.service یا راه‌اندازی مجدد Dovecot نبود. این قانون فقط پورت‌های مشخص‌شده را برای IPهای مسدود محدود می‌کند؛ فایروال عمومی سرور نیست.

## ۳.۵ ـ تأیید نهایی

```bash
systemctl is-active fail2ban dovecot
systemctl is-enabled fail2ban
fail2ban-client get dovecot bantime
fail2ban-client get logtarget
```

| معیار | نتیجه گزارش‌شده |
|---|---|
| Fail2Ban | active |
| Dovecot | active |
| راه‌اندازی خودکار Fail2Ban | enabled |
| مدت مسدودسازی پایه | 86400 ثانیه |
| مسیر لاگ | /var/log/fail2ban.log |
| آزمون عملکرد ایمیل | موفق، طبق اعلام کاربر |
| مسدودسازی خودکار IP مهاجم | موفق |

## دستورات نگهداری و بازگشت

```bash
fail2ban-client status dovecot
tail -n 50 /var/log/fail2ban.log
nft list ruleset
# رفع مسدودیت یک IP پس از بررسی و تأیید مجاز بودن آن:
# fail2ban-client set dovecot unbanip IP_ADDRESS
```

برای توقف موقت فقط Jail مربوط به Dovecot در صورت ضرورت:

```bash
fail2ban-client stop dovecot
```

برای بازگشت پایدار، enabled را در بخش dovecot فایل اختصاصی به false تغییر دهید، سپس `fail2ban-client -t` و `fail2ban-client reload` را اجرا کنید. فایل پشتیبان قبل از تغییرات نیز در /root قرار دارد (در صورت اجرای دستور پشتیبان‌گیری). از پاک کردن کل ruleset خودداری شود.

## محدودیت‌ها و اقدامات باقی‌مانده

- این مرحله فقط حفاظت Dovecot را تأیید می‌کند؛ Exim، SSH، DirectAdmin و Webmail جداگانه بررسی می‌شوند.
- مسدودسازی IP به تنهایی عدم نفوذ قبلی را ثابت نمی‌کند. ورودهای موفق مشکوک باید بررسی شوند.
- پوشش همه قالب‌های خطای احتمالی و عملکرد IPv6 هنوز جداگانه آزمایش نشده است.
- تنظیم SELinux تغییری نکرده است (پیش‌تر Disabled گزارش شد).
- مرحله بعد: محافظت Exim در برابر SMTP Brute Force.
