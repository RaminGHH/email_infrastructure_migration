# مستند بررسی سرور مبدأ پیش از مهاجرت ایمیل

**پروژه:** Mail Server Migration – azinforge.com  
**فاز:** 01 – Source Server Assessment  
**تاریخ بررسی:** 2026-11-28  
**وضعیت:** بررسی اولیه و تکمیلی انجام شده؛ انتقال و بکاپ مستقل هنوز تأیید نشده‌اند.

## 1. هدف و محدوده پروژه

انتقال سرویس ایمیل دامنه `azinforge.com` از سرور CentOS قدیمی به سرور جدید، با حفظ ایمیل‌ها، پوشه‌ها، حساب‌های کاربری، رمزهای عبور (در صورت سازگاری)، تنظیمات ایمیل و حداقل اختلال در Outlook و سایر کلاینت‌ها.

دامنه‌های `azinforge.ir` و `azin-forge.ir` در سرور مبدأ وجود دارند، ولی طبق تصمیم کاربر خارج از محدوده مهاجرت هستند.

## 2. مشخصات سرور مبدأ

| پارامتر | نتیجه بررسی |
|---|---|
| IP | `5.182.44.182` |
| SSH | Root، پورت `3031`، دسترسی تأیید شد |
| Hostname مشاهده‌شده | `myserver` |
| سیستم‌عامل | CentOS Linux 7.9.2009 (Core) |
| DirectAdmin | غیرقابل اجرا، خطای GLIBC |
| Exim | 4.96-58، در حال اجرا |
| Dovecot | 2.3.20، در حال اجرا |
| Rsync | 3.1.2، Protocol 31 |
| IMAP / POP3 | فعال؛ در خروجی سرویس Dovecot مشاهده شد |
| Mail Storage | Maildir |
| دامنه هدف | `azinforge.com` |
| مالک دامنه | `azinforg` |
| UID / GID مالک | 1004 / 1006 |
| GID گروه mail | 12 |
| ظرفیت دیسک اصلی | 205 GiB |
| فضای مصرف‌شده | 187 GiB (97%) |
| فضای قابل استفاده | 7.5 GiB |
| مصرف Inode | 2% |
| حجم مسیر imap مالک | حدود 176 GiB |
| حجم Maildir اکانت سیستمی | 348 KiB |
| صف Exim | 2 پیام در زمان بررسی |

> هشدار: به دلیل مصرف 97 درصدی دیسک، بکاپ کامل نباید روی همان دیسک ایجاد شود. DirectAdmin، GLIBC یا سیستم‌عامل مبدأ نیز در این مرحله نباید ارتقا یا نصب مجدد شوند.

## 3. علت خرابی DirectAdmin

دستور اجراشده:

```bash
/usr/local/directadmin/directadmin -v
```

خطاهای ثبت‌شده:

```text
/lib64/libc.so.6: version `GLIBC_2.28' not found
/lib64/libc.so.6: version `GLIBC_2.25' not found
```

فایل اجرایی موجود به نسخه‌ای از GLIBC نیاز دارد که در سیستم فعلی موجود نیست. نسخه DirectAdmin به دلیل عدم اجرای فایل مشخص نشد. Exim و Dovecot مستقل از این مشکل همچنان در حال اجرا بودند؛ صحت کامل ارسال و دریافت باید با تست عملی تأیید شود.

## 4. بررسی حساب‌ها و فضای ایمیل

| دامنه | تعداد ردیف فایل passwd | محدوده |
|---|---:|---|
| azinforge.com | 37 | انتقال |
| azin-forge.ir | 2 | خارج از محدوده |
| azinforge.ir | 1 | خارج از محدوده |

برای دامنه هدف، 36 پوشه صندوق ایمیل مشاهده شد. اختلاف مربوط به نام `azinforg` است که احتمالاً از Maildir اکانت سیستمی استفاده می‌کند. این فرض باید با `doveadm user` روی اکانت مربوطه تأیید شود. هیچ پوشه صندوق بدون حساب متناظر در مقایسه انجام‌شده مشاهده نشد.

### بزرگ‌ترین صندوق‌ها

| حساب | حجم تقریبی |
|---|---:|
| sales | 71 GiB |
| m.sajedi | 48 GiB |
| commercial | 37 GiB |
| info.t | 7.8 GiB |
| financial | 2.4 GiB |
| commercial1 | 2.3 GiB |
| supplies2 | 1.1 GiB |

سه صندوق اول حدود 156 GiB، معادل تقریباً 89 درصد حجم اعلام‌شده، را اشغال می‌کنند.

## 5. مسیرهای شناسایی‌شده برای حفاظت و انتقال

| مسیر | کاربرد |
|---|---|
| `/home/azinforg/imap/azinforge.com/` | صندوق‌های مجازی و پوشه‌های ایمیل |
| `/home/azinforg/Maildir/` | صندوق کاربر سیستمی |
| `/etc/virtual/azinforge.com/passwd` | اطلاعات حساب‌ها و هش رمزها |
| `/etc/virtual/azinforge.com/passwd_alt` | فایل موجود؛ نقش و سازگاری نیازمند بررسی |
| `/etc/virtual/azinforge.com/aliases` | Alias / Forwarder |
| `/etc/virtual/azinforge.com/quota` | سهمیه صندوق‌ها |
| `/etc/virtual/azinforge.com/filter` و `filter.conf` | فیلترهای ایمیل |
| `/etc/virtual/azinforge.com/dkim.private.key` | کلید خصوصی DKIM (محرمانه) |
| `/etc/virtual/azinforge.com/dkim.public.key` | کلید عمومی DKIM |
| `/usr/local/directadmin/data/users/azinforg/` | تنظیمات کاربر و دامنه در DirectAdmin |
| `/var/named/azinforge.com.db` | نسخه محلی DNS Zone |

وجود فایل‌ها تأیید شده است، نه سلامت یا سازگاری کامل محتویات. فایل‌های تنظیمات نباید بدون بررسی روی سرور مقصد جایگزین شوند. هش رمزها و کلید خصوصی DKIM در این مستند درج نشده‌اند.

## 6. تنظیمات Dovecot و حفاظت از شناسه ایمیل‌ها

تنظیمات مشاهده‌شده:

```ini
mail_location = maildir:~/Maildir
pop3_uidl_format = %08Xu%08Xv
pop3_save_uidl = no
```

افزونه‌های `quota`، `imap_quota`، `sieve` و `zlib` در خروجی تنظیمات مشاهده شدند. فعال بودن `zlib` احتمال وجود ایمیل فشرده را مطرح می‌کند؛ سازگاری نسخه مقصد و قابلیت خواندن پیام‌های فشرده باید آزمایش شود.

در صندوق نمونه `sales` وجود ساختار زیر تأیید شد:

- `cur/`، `new/`، `tmp/` و پوشه‌های مخفی مانند `.Sent`، `.Drafts` و `.Trash`
- `dovecot-uidlist`، `dovecot-uidvalidity` و `dovecot-uidvalidity.*`
- `dovecot-keywords`، `subscriptions` و `maildirsize`
- فایل‌های index و cache مربوط به Dovecot

شناسه‌ها، نام فایل‌ها، زمان تغییر، پوشه‌ها و وضعیت پیام‌ها باید حفظ شوند. سازگاری index/cache در نسخه مقصد باید بررسی شود. UIDL قبل و بعد از مهاجرت مقایسه شود تا ریسک دانلود مجدد پیام‌های POP3 در Outlook کاهش یابد. پیام‌هایی که قبلاً با POP3 از سرور حذف شده‌اند در این انتقال قابل بازیابی نیستند.

## 7. بررسی DNS و تصمیم‌های پیشنهادی

مقادیر زیر از **فایل DNS محلی سرور مبدأ** استخراج شده‌اند؛ DNS عمومی هنوز تأیید نشده است.

| رکورد | مقدار فعلی محلی | تصمیم پیشنهادی |
|---|---|---|
| MX | `10 mail.azinforge.com.` | حفظ نام مقصد MX |
| A: mail, smtp, pop | `5.182.44.182` | تغییر به IP جدید هنگام انتقال نهایی |
| NS | `ns1.azinforge.com.` و `ns2.azinforge.com.` | بررسی DNS عمومی، delegation و glue |
| A: ns1, ns2 | `5.182.44.182` | در صورت میزبانی DNS روی مبدأ، انتقال DNS ضروری است |
| DKIM | `x._domainkey` | ترجیحاً حفظ کلید قبلی در صورت سالم و امن بودن؛ در غیر این صورت Selector جدید |
| SPF | مطابق متن زیر | اضافه کردن IP جدید پیش از انتقال |
| DMARC | مطابق متن زیر | حفظ سیاست فعلی |
| PTR | بررسی نشده | تنظیم و بررسی برای IP جدید |
| TTL | 3600 ثانیه | بررسی و کاهش پیش از تغییر در صورت امکان |

### SPF فعلی

```text
v=spf1 a mx ip4:51.91.113.250 ip4:5.182.44.182 include:_spf.google.com -all
```

پیش از مهاجرت، IP جدید به همین رکورد اضافه شود. IP قدیمی پس از توقف کامل ارسال از مبدأ حذف شود. کاربرد IP دیگر و مجوز Google قبل از حذف بررسی شود. فقط یک رکورد SPF منتشر شود.

### DMARC فعلی

```text
v=DMARC1; p=quarantine; rua=mailto:admin@azinforge.com; ruf=mailto:admin@azinforge.com; adkim=s; aspf=s; pct=100
```

رکورد TXT با نام `_dmarc`؛ پیشنهاد فعلی حفظ مقدار است.

### DKIM

Selector فعلی `x` و نام رکورد `x._domainkey.azinforge.com` است. فایل‌های کلید عمومی و خصوصی در مبدأ موجودند. در صورت تولید کلید جدید، بهتر است Selector جداگانه تعریف شود تا در دوره هم‌زمانی سرورها امضای قبلی مختل نشود. هیچ تغییری در DNS تا این مرحله تأیید نشده است.

## 8. دستورات اجراشده در بررسی مبدأ

```bash
cat /etc/redhat-release
/usr/local/directadmin/directadmin -v
service exim status
service dovecot status
cat /etc/virtual/domainowners
ls -ld /home/*/imap
ls -ld /home/*/Maildir
du -sh /home/*/imap /home/*/Maildir 2>/dev/null
df -h
df -ih
wc -l /etc/virtual/*/passwd
id azinforg
getent group mail
exim -bpc
ls -lah /etc/virtual/azinforge.com/
ls -lah /usr/local/directadmin/data/users/azinforg/
du -sh /home/azinforg/imap/azinforge.com/* | sort -hr
ls -l /var/named/azinforge.com.db
rsync --version | head -n 2
dovecot --version
exim -bV | head -n 3
doveconf -n | grep -E 'mail_location|mail_home|mail_uid|mail_gid|pop3_uidl|mail_plugins'
doveconf -a | grep -E 'pop3_uidl_format|pop3_save_uidl'
export LC_ALL=C
comm -23 \
  <(cut -d: -f1 /etc/virtual/azinforge.com/passwd | sort -u) \
  <(find /home/azinforg/imap/azinforge.com/ -mindepth 1 -maxdepth 1 -type d -printf '%f\n' | sort -u)
comm -13 \
  <(cut -d: -f1 /etc/virtual/azinforge.com/passwd | sort -u) \
  <(find /home/azinforg/imap/azinforge.com/ -mindepth 1 -maxdepth 1 -type d -printf '%f\n' | sort -u)
ls -lah /home/azinforg/imap/azinforge.com/sales/Maildir/
cat /var/named/azinforge.com.db
```

## 9. روش پیشنهادی مهاجرت (هنوز اجرا نشده)

روش انتخاب‌شده برای انتقال اولیه داده‌ها: Rsync over SSH، بدون نیاز به اجرای DirectAdmin مبدأ و بدون ایجاد آرشیو کامل روی دیسک مبدأ. پس از تهیه نسخه مستقل و آماده‌سازی سرویس مقصد، یک حساب کوچک آزمایش شود؛ سپس انتقال اولیه و همگام‌سازی نهایی با کنترل نوشتن روی مبدأ، مدیریت صف SMTP و ایمیل‌های جدید انجام شود. UID/GID مقصد و روش احراز هویت قبل از بازیابی حساب‌ها بررسی شوند.

## 10. چک‌لیست وضعیت پروژه

### فاز 01 – بررسی سرور مبدأ

- [x] تأیید دسترسی SSH و Root
- [x] بررسی سیستم‌عامل و علت خرابی DirectAdmin
- [x] بررسی وضعیت و نسخه Exim، Dovecot و Rsync
- [x] بررسی فضای دیسک و Inode
- [x] تعیین دامنه هدف، مالک، UID و GID
- [x] شمارش حساب‌ها و مقایسه با پوشه‌های ایمیل
- [x] شناسایی حجم صندوق‌ها و مسیرهای اطلاعات
- [x] شناسایی فایل‌های حساب، Alias، Quota، فیلتر و DKIM
- [x] بررسی ساختار Maildir نمونه و تنظیمات POP3 UIDL
- [x] بررسی تعداد پیام‌های صف Exim
- [x] بررسی DNS Zone محلی و ثبت SPF، DKIM و DMARC
- [ ] تأیید نگاشت صندوق `azinforg`، نقش `passwd_alt` و سازگاری هش‌ها
- [ ] تأیید DNS عمومی، delegation و PTR فعلی
- [ ] تأیید وجود بکاپ مستقل و قابل بازیابی

### فاز 02 – آماده‌سازی مقصد

مشخصات اعلام‌شده: Ubuntu 26 (نسخه دقیق تأیید نشده)، 2 vCPU، حافظه احتمالاً 8 GB، دیسک سیستم‌عامل 80 GB و دیسک مجزای اطلاعات 420 GB.

- [ ] بررسی نسخه سیستم‌عامل، RAM، دیسک‌ها، فایل‌سیستم و Mount
- [ ] تعیین مسیر دائمی ذخیره‌سازی ایمیل (پیشنهاد `/home` در صورت استفاده از DirectAdmin)
- [ ] بررسی نصب و سازگاری DirectAdmin / انتخاب Mail Server
- [ ] پیکربندی سرویس‌ها، بررسی امکان ارسال SMTP و PTR

### فاز 03 – انتقال و تست

- [ ] تهیه بکاپ مستقل از داده‌ها و تنظیمات
- [ ] ایجاد دامنه و بازسازی حساب‌ها با حفظ رمز در صورت سازگاری
- [ ] انتقال تنظیمات و DKIM
- [ ] انتقال آزمایشی یک صندوق و بررسی IMAP/POP3، UIDL و پیام‌های فشرده
- [ ] انتقال اولیه کل صندوق‌ها
- [ ] کنترل مالکیت، دسترسی‌ها، تعداد پیام‌ها و صحت اطلاعات
- [ ] تست ارسال، دریافت، TLS، SPF، DKIM و DMARC
- [ ] مدیریت صف، کنترل نوشتن روی مبدأ و همگام‌سازی نهایی
- [ ] تغییر DNS و کنترل Outlook کاربران
- [ ] تأیید نهایی و خروج کنترل‌شده سرور قدیمی از مدار

**نقطه توقف فعلی:** بررسی خروجی‌های مبدأ انجام شده است. آماده‌سازی عملی مقصد، انتقال فایل‌ها، تغییر DNS، و تهیه بکاپ مستقل هنوز در گفتگو تأیید نشده‌اند. هیچ سرویس فعالی روی مبدأ نباید فعلاً متوقف شود.
