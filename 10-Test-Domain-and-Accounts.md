# 10 – ایجاد پکیج و شروع آماده‌سازی دامنه آزمایشی

**تاریخ:** 2026-12-01  
**وضعیت:** پکیج آزمایشی به گفته کاربر ساخته شد؛ ایجاد User، دامنه و صندوق‌های آزمایشی هنوز با خروجی تأیید نشده است.

## 1. هدف و محدوده

آزمایش سرویس ایمیل بدون تغییر DNS/MX اصلی یا ایجاد مسیریابی local برای دامنه عملیاتی. این فایل فقط تا نقطه فعلی مستند می‌شود؛ تست ارسال/دریافت و ساخت صندوق‌ها به عنوان کار انجام‌شده ثبت نشده‌اند.

## 2. ساخت User Package (Modify از UI)

در DirectAdmin، سطح Admin Level → Account Manager → Add New User باز شد. پیام `there are no packages created yet` و لینک Create package مشاهده شد. مسیر UI بسته به نسخه/سطح دسترسی ممکن است تفاوت داشته باشد.

در پروژه فعلی، کاربر پس از پیشنهاد ساخت package پاسخ «اوکی» داد؛ مقادیر زیر **مقادیر پیشنهادشده** هستند و snapshot تنظیمات ذخیره‌شده ارائه نشده است. در پروژه دیگر محدودیت‌ها را با نیاز محیط آزمایشی تطبیق بده.

| گزینه | مقدار پیشنهادی |
|---|---|
| Package Name | mail-test |
| Bandwidth | Unlimited |
| Disk Space | 2048 MB |
| Inodes | Unlimited |
| Domains | 1 |
| Subdomains | 0 |
| E-mail Accounts / Forwarders | 5 / 5 |
| Mailing Lists / Autoresponders | 0 / 5 |
| MySQL Databases / Domain Pointers / FTP Accounts | 0 / 0 / 0 |
| SSL Access | ON |
| PHP / CGI / SSH / DNS Control / Cron | OFF |
| SpamAssassin | ON (اگر backend واقعاً نصب و فعال باشد) |
| Catch-All E-mail | OFF |

این پکیج برای ایمیل آزمایشی است، نه هاست وب تولید. صفر یا Unlimited باید مطابق معنای فیلد در UI همان نسخه انتخاب شود. به‌خصوص تعداد FTP صفر لزوماً حساب سیستمی را حذف نمی‌کند.

## 3. نقطه توقف فعلی – User آزمایشی (هنوز تأیید نشده)

در Add New User مقادیر زیر پیشنهاد شد؛ ساخت حساب نیاز به اقدام مدیر در پنل دارد. ثبت این جدول به معنی اجرای عملیات نیست.

| فیلد | مقدار |
|---|---|
| Username | mailtest |
| Domain | mailtest.azinforge.com |
| Package | mail-test |
| IP | 185.213.165.86 |
| Email | ایمیل موجود مدیر سرور |
| Password | قوی، اختصاصی و محفوظ در password manager |
| Send Email Notification | OFF |

دامنه اصلی `azinforge.com` در این مرحله به DA اضافه نمی‌شود. DNS عمومی و MX اصلی نیز تغییر نمی‌کند. بعد از ساخت User، ابتدا این دستورات Read-only اجرا شوند:

```bash
TEST_USER='mailtest'
TEST_DOMAIN='mailtest.azinforge.com'
id "$TEST_USER"
ls -ld "/home/$TEST_USER"
grep -F "$TEST_DOMAIN" /etc/virtual/domainowners
da config-get quota_partition
```

انتظار: UID/GID واقعی کاربر، وجود home متعلق به کاربر، ثبت دامنه با مالک mailtest و quota_partition=/home. خروجی این دستورات تا زمان ثبت مستند دریافت نشده است. وضعیت ذخیره پکیج نیز از UI کنترل شود.

## 4. چک‌لیست ادامه (فقط فهرست، هنوز اجرا نشده)

- [x] مشاهده نبود User Package.
- [x] ساخت Package به گفته کاربر؛ مقادیر ذخیره‌شده مستقلاً تأیید نشده‌اند.
- [ ] تأیید ایجاد User و دامنه آزمایشی.
- [ ] ایجاد `test1@mailtest.azinforge.com` و `test2@mailtest.azinforge.com`.
- [ ] تست Maildir، Webmail (در صورت نصب)، SMTP AUTH، Outlook POP3/IMAP و quota.
- [ ] طراحی و ایجاد DNS فقط برای دامنه آزمایشی و تست ارسال/دریافت واقعی خارجی و SPF/DKIM/DMARC.

## 5. Rollback و احتیاط

اگر Package اشتباه ساخته شده و کاربری به آن وابسته نیست، از UI اصلاح یا حذف شود. اگر User ساخته شد، حذف آن می‌تواند تمام داده‌های همان حساب را حذف کند؛ قبل از حذف، مالکیت دامنه و نبود داده مورد نیاز را کنترل و بکاپ بگیر. نام دامنه آزمایشی نباید با دامنه تولید یا hostname سرور تداخل داشته باشد.

**نقطه ادامه پروژه:** دریافت خروجی چهار دستور بخش 3. ورود به مهاجرت واقعی همچنان به Gateهای README وابسته است.
