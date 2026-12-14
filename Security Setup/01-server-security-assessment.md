# مرحله ۱ ـ بررسی وضعیت اولیه امنیت سرور ایمیل آذین فورج

**وضعیت:** تکمیل شده | **تاریخ بررسی:** 2026-12-13

## ۱.۱ ـ بررسی سیستم‌عامل و نسخه DirectAdmin

```bash
cat /etc/os-release
da version
```

## ۱.۲ ـ بررسی وجود ابزارهای امنیتی

```bash
command -v csf
command -v fail2ban-client
systemctl is-active csf lfd fail2ban
systemctl is-active firewalld nftables ufw
```

## ۱.۳ ـ بررسی قوانین فایروال

```bash
iptables -L -n
nft list ruleset
```

اگر ابزار نصب نباشد، پیام `command not found` طبیعی است. خروجی iptables در بررسی اولیه ارسال نشد؛ نبود قوانین آن تأیید نشده است.

## ۱.۴ ـ بررسی پورت‌ها و سرویس‌های در حال اجرا

```bash
ss -tulnp
```

پورت‌های شناسایی‌شده: 21، 25، 53، 80، 110، 143، 443، 465، 587، 993، 995، 2222، 3031، 3306، 4190 و 44807. پورت‌های محلی دیگری نیز وجود دارند. Listen بودن به معنی دسترسی قطعی از اینترنت نیست.

## ۱.۵ ـ بررسی محل ثبت لاگ Dovecot

```bash
doveconf -n | grep -E 'log_path|syslog_facility'
journalctl -u dovecot -n 30 --no-pager
```

## ۱.۶ ـ نتیجه ثبت‌شده

- سیستم‌عامل: AlmaLinux 10.3
- DirectAdmin: 1.714
- CSF و Fail2Ban در بررسی اولیه در PATH یافت نشدند.
- سرویس‌های firewalld، nftables و ufw غیرفعال بودند.
- ابزار nft در بررسی اولیه نصب نبود.
- ثبت لاگ Dovecot در Systemd Journal تأیید شد.
- SSH روی پورت 3031 و DirectAdmin روی پورت 2222 در حال Listen هستند.
- دسترسی خارجی MySQL و ماهیت سرویس checkstatus نیازمند بررسی تکمیلی است.
- وضعیت فایروال دیتاسنتر مشخص نیست.

تمام دستورات این مرحله صرفاً تشخیصی هستند و تنظیمات را تغییر نمی‌دهند.
