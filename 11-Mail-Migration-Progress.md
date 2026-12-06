# 11 – بررسی مبدأ و مقصد و مهاجرت آزمایشی ایمیل

**پروژه:** Mail Server Migration – azinforge.com  
**تاریخ:** 2026-12-02  
**فاز:** 03 – Mail Data Migration  
**وضعیت:** انتقال آزمایشی Maildir و ورودی passwd انجام شده؛ اعتبارسنجی نهایی و مهاجرت کامل باقی مانده است.

## 1. مشخصات و تطبیق سرورها

| پارامتر | مبدأ | مقصد |
|---|---|---|
| IP | 5.182.44.182 | 185.50.38.153 (جدید) |
| Hostname | myserver (prompt) | af-emails.azinforge.com |
| SSH مقصد | — | 3031 |
| DA User | azinforg | azinforg |
| UID/GID کاربر | 1004/1006 | 1004/1004 |
| UID/GID mail | 8/12 | 8/12 |
| Dovecot | 2.3.20 | 2.4.5 |
| Mail Storage | Maildir | Maildir |
| Compression | zlib | mail_compress |
| فضای آزاد ثبت‌شده | 7G (97% مصرف) | 412G |
| Quota کاربر | Unlimited | Soft: 300G / Hard: 330G |
| تعداد اکانت مجاز | Unlimited | 100 |
| Exim Queue در زمان بررسی | 0 | 2 |

مبدأ دارای 37 ورودی passwd و 36 دایرکتوری صندوق مجازی است؛ حجم imap حدود 176 GiB و Maildir سیستمی 348 KiB است. سه صندوق sales، m.sajedi و commercial به‌ترتیب حدود 71، 48 و 38 GiB هستند. دامنه azinforge2.com خارج از محدوده است.

## 2. تغییر IP و DNS

- IP قبلی مقصد: `185.213.165.86`؛ IP جدید: `185.50.38.153`؛ رابط جدید: `eth1`.
- رکورد A و Exim primary_hostname صحیح گزارش شدند.
- PTR جدید در Cloudflare برابر `af-emails.azinforge.com.` بود؛ Google هنوز مقدار قبلی را با TTL باقی‌مانده 446 ثانیه نشان می‌داد. همگرایی نهایی تأیید نشده است.
- MX اصلی در این مرحله تغییر نکرده است.

## 3. انتقال آزمایشی صندوق test

مسیر انتقال: `/home/azinforg/imap/azinforge.com/test/`

دستور انتقال از مبدأ:

```bash
rsync -avH --progress -e 'ssh -p 3031' \
/home/azinforg/imap/azinforge.com/test/ \
root@185.50.38.153:/home/azinforg/imap/azinforge.com/test/
```

نتیجه مشاهده‌شده در مقصد:

- 70 فایل و دایرکتوری، همگی متعلق به `azinforg:mail`.
- فایل‌های `dovecot-uidlist`، `dovecot-uidvalidity`، `subscriptions` و `maildirsize` موجودند.
- حجم تخصیص‌یافته مبدأ 280K و مقصد 180K؛ احتمال تفاوت تخصیص بلوک‌ها وجود دارد، اما checksum هنوز تأیید نشده است.
- به دلیل تفاوت GID کاربر، از `--numeric-ids` استفاده نشد.

## 4. انتقال آزمایشی احراز هویت

ساختار passwd مبدأ و مقصد 9 فیلدی است. ورودی test در مبدأ دارای UID=1004، GID=12 و Home صحیح بود. انتقال همان ورودی همراه هش رمز از طریق SSH طبق اعلام کاربر انجام شد؛ رمز اصلی در دسترس نیست و موفقیت login هنوز اثبات نشده است. بکاپ passwd مقصد و اجرای دقیق مراحل واردکردن ورودی مستقلاً تأیید نشده‌اند.

## 5. محدوده انتقال اصلی (هنوز انجام نشده)

- `/home/azinforg/imap/azinforge.com/` به همراه metadata و Sieve موجود در مسیرهای مربوطه.
- `/home/azinforg/Maildir/` برای صندوق سیستمی؛ احراز هویت سیستمی جداگانه بررسی شود.
- `/etc/virtual/azinforge.com/`: فایل‌های passwd، passwd_alt، aliases، quota، limit، DKIM keys، filter/filter.conf، autoresponder.conf، vacation.conf و reply پس از بررسی سازگاری. فایل‌های مصرف و cache ترجیحاً بازسازی شوند؛ majordomo و سوابق ورود حسب نیاز.
- کانفیگ عمومی Exim/Dovecot، فایل‌های کاربران سیستم و domainowners/domains به‌صورت کامل جایگزین نشوند.

## 6. نقطه ادامه پروژه

روی هر دو سرور، مقایسه checksum صندوق test (از مبدأ):

```bash
rsync -aHnci --delete -e 'ssh -p 3031' \
/home/azinforg/imap/azinforge.com/test/ \
root@185.50.38.153:/home/azinforg/imap/azinforge.com/test/
```

این دستور Dry-run است و حذف واقعی ندارد.

روی مقصد:

```bash
doveadm user test@azinforge.com
doveadm mailbox list -u test@azinforge.com
```

روی هر دو سرور:

```bash
doveadm mailbox status -u test@azinforge.com 'messages uidvalidity uidnext' '*'
```

- [x] بررسی مبدأ و مقصد، ظرفیت و Quota
- [x] انتقال واقعی Maildir آزمایشی و بررسی مالکیت
- [x] انتقال ورودی passwd آزمایشی (طبق اعلام کاربر)
- [ ] تأیید checksum، userdb، خواندن پیام‌ها و شناسه‌ها؛ مقایسه UIDL واقعی POP3 و تست Outlook
- [ ] تست احراز هویت با حساب کنترل‌شده؛ رمز test تغییر نکند
- [ ] بررسی صف Exim مقصد، همگرایی PTR و SMTP خارجی پس از تغییر IP
- [ ] تأیید امنیت/اصالت نصب DA، بکاپ مستقل و امکان بازیابی؛ به دلیل فضای محدود مبدأ بکاپ حجیم محلی ساخته نشود
- [ ] انتقال اولیه، Delta Sync، برنامه Cutover/Rollback و تغییر MX

**محدودیت:** این گزارش بر مبنای خروجی‌های ارائه‌شده و اعلام کاربر است؛ هیچ دستور روی سرورها توسط دستیار اجرا نشده و انتقال کامل یا آمادگی Production تأیید نشده است.
