# 12 – انتقال اطلاعات ایمیل و رخداد خرابی DirectAdmin

**پروژه:** Mail Server Migration – azinforge.com  
**تاریخ:** 2026-12-03  
**فاز:** 03 – Mail Data Migration / Validation  
**وضعیت:** انتقال اولیه محتوا و تنظیمات انجام شده؛ Cutover انجام نشده است.

## 1. مشخصات محیط

| پارامتر | مبدأ | مقصد |
|---|---|---|
| IP | 5.182.44.182 | 185.50.38.153 |
| Hostname | myserver (نام مشاهده‌شده در shell) | af-emails.azinforge.com |
| User | azinforg | azinforg |
| UID کاربر | 1004 | 1004 |
| GID حساب سیستمی | 1006 | 1004 |
| مالکیت مورد انتظار Maildir | 1004:12 (azinforg:mail) | 1004:12 |
| Dovecot | 2.3.20 | 2.4.5 |
| SSH مقصد | — | 3031 |

IP قبلی مقصد 185.213.165.86 بود. رکورد A نام af-emails به IP جدید اشاره می‌کند. PTR جدید در Cloudflare مشاهده شد؛ Google هنوز پاسخ قدیمی با TTL باقی‌مانده 446 ثانیه داشت. همگرایی نهایی مستقلاً تأیید نشده است. MX اصلی تغییر نکرده است.

## 2. انتقال اولیه Maildir

صندوق test قبلاً به‌صورت آزمایشی منتقل شده بود. Roundcube طبق اعلام کاربر بالا آمد و ورود IMAP آزمایشی در لاگ مشاهده شد. رمز اصلی test در اختیار مدیر نبود؛ ورود با رمز اصلی تأیید نشده است.

دستور انتقال اولیه اجراشده روی مبدأ:

```bash
screen -S mail-migration
rsync -aH \
--partial \
--info=progress2 \
--stats \
--log-file=/root/mail-migration.log \
-e 'ssh -p 3031' \
/home/azinforg/imap/azinforge.com/ \
root@185.50.38.153:/home/azinforg/imap/azinforge.com/
```

- `screen -S` نشست مستقل با نام مشخص ایجاد می‌کند.
- `-aH` ساختار، زمان، مالکیت، Permission، لینک‌ها و Hardlink را حفظ می‌کند.
- `--partial` فایل ناقص را برای ادامه انتقال نگه می‌دارد.
- `--info=progress2` پیشرفت کلی و `--stats` آمار نهایی را نمایش می‌دهند.
- `--log-file` گزارش را در مسیر مشخص‌شده ذخیره می‌کند.
- `-e` انتقال SSH روی پورت 3031 را تعیین می‌کند؛ دو مسیر آخر مبدأ و مقصد هستند.
- `--delete` و `--numeric-ids` استفاده نشدند.

### نتیجه واقعی

| شاخص | مقدار |
|---|---:|
| تعداد موارد | 118,222 |
| فایل‌های عادی منتقل‌شده | 111,786 |
| حجم منتقل‌شده | 188,244,030,946 bytes (حدود 175.32 GiB) |
| زمان نمایش‌داده‌شده | 1:10:54 |
| سرعت نمایش‌داده‌شده | 42.20 MB/s |
| to-chk | 0/118222 |
| حذف فایل | 0 |
| حجم Maildir مقصد | 176G |
| تعداد دایرکتوری صندوق در مقصد | 36 |

آمار نهایی بدون خطای قابل مشاهده ثبت شد؛ کد خروج `echo $?` در خروجی‌های دریافتی ثبت نشده است. این انتقال اولیه از مبدأ فعال انجام شده، نه یک Snapshot سازگار یا همگام‌سازی نهایی. دامنه azinforge2.com خارج از محدوده است.

## 3. ظرفیت و Quota مقصد

```bash
lsblk
du -sh /home/azinforg/imap/azinforge.com/
df -h /home
xfs_quota -x -c 'quota -h -u azinforg' /home
ls -ld /home/azinforg/imap/azinforge.com/*/ | wc -l
```

به‌ترتیب: نمایش دیسک‌ها، حجم داده، فضای فایل‌سیستم، محدودیت کاربر و تعداد دایرکتوری صندوق‌ها.

| شاخص | نتیجه |
|---|---|
| دیسک سیستم | 80G؛ root روی /dev/sda4 |
| دیسک ایمیل | 420G؛ /dev/sdb1 روی /home |
| مصرف /home | 184G (44%) |
| فضای آزاد /home | 237G |
| مصرف Quota کاربر | 175.5G |
| Soft / Hard | 400G / 440G (در آخرین خروجی؛ قبلاً 300G / 330G) |
| فضای آزاد root | 74G؛ مصرف 7% |

Hard limit از ظرفیت کل دیسک بیشتر است؛ فضای واقعی دیسک همچنان محدودکننده است. تغییر Quota به 400G در خروجی مشاهده شد، اما فرمان تغییر در گفتگو ثبت نشده است.

## 4. اصلاح مالکیت

شش مورد با UID 1005 (مالک قدیمی azinfor1) شناسایی شدند. برخی لینک‌های Sieve متعلق به مالک قدیمی بودند. دستور زیر در مقصد و سهواً در مبدأ نیز اجرا شد:

```bash
find /home/azinforg/imap/azinforge.com/ \
-uid 1005 -exec chown -h azinforg:mail {} +
```

`-uid` موارد متعلق به شناسه عددی مشخص را انتخاب می‌کند؛ `chown -h` مالکیت خود لینک را تغییر می‌دهد، نه مقصد لینک؛ `{} +` موارد یافته‌شده را گروهی به chown می‌دهد.

```bash
find /home/azinforg/imap/azinforge.com/ \
-printf '%U:%G\n' | sort | uniq -c
```

این دستور مالکیت عددی را شمارش می‌کند. نتیجه واقعی: مبدأ 118227 و مقصد 118225 مورد، همگی 1004:12. محتوای پیام‌ها با chown تغییر نمی‌کند؛ با این حال مبدأ دیگر از نظر metadata کاملاً دست‌نخورده نیست.

## 5. بررسی Delta Sync

دستور پیشنهادی روی مبدأ (Dry-run):

```bash
rsync -aHni --stats \
--chown=azinforg:mail \
-e 'ssh -p 3031' \
/home/azinforg/imap/azinforge.com/ \
root@185.50.38.153:/home/azinforg/imap/azinforge.com/
```

`-n` مانع تغییر واقعی است؛ `-i` اختلاف‌ها را نشان می‌دهد؛ `--chown` مالکیت مقصد را یکدست می‌کند. سایر گزینه‌ها مشابه انتقال اولیه‌اند.

نتیجه آخر: 118227 مورد، 10 فایل جدید، 33 فایل نیازمند انتقال، 56,957,497 bytes (54.32 MiB). اختلاف شامل پیام و metadata است. بخشی از خروجی rsync اشتباهاً در shell وارد شد و خطاهای Bash ایجاد کرد؛ در متن ارسالی نشانه‌ای از اجرای دستور مخرب دیده نشد. Delta واقعی نهایی هنوز انجام نشده است. نبود حذف در این گزارش به معنی نبود فایل اضافی مقصد نیست، زیرا `--delete` استفاده نشده بود.

## 6. انتقال تنظیمات دامنه

مسیر: `/etc/virtual/azinforge.com/`

| فایل | وضعیت |
|---|---|
| passwd | منتقل شده؛ 37 سطر شامل حساب azinforg |
| passwd_alt | منتقل شده؛ ورودی commercial5 در مبدأ مشاهده شد |
| aliases | منتقل شده؛ azinforg: azinforg و *: :fail: |
| quota | منتقل شده؛ 614 bytes |
| limit/ | منتقل شده؛ مبدأ 23 فایل محدودیت ارسال داشت |
| filter | منتقل شده؛ 1.3K، نیازمند تست واقعی |
| filter.conf | منتقل شده؛ 486 bytes، 11 قانون |
| autoresponder.conf | منتقل شده؛ خالی |
| vacation.conf | منتقل شده؛ خالی |
| reply/ | منتقل شده؛ خالی |
| dkim.private.key / dkim.public.key | عمداً منتقل نشدند؛ تصمیم به تولید کلید جدید پس از رفع مشکل امنیت |
| usage / usage.cache / dovecot.bytes | انتقال عمومی انجام نشد؛ داده‌های مصرف محلی نیازمند بررسی |

دستور انتقال گروهی تنظیمات (مبدأ):

```bash
rsync -av -e 'ssh -p 3031' \
/etc/virtual/azinforge.com/aliases \
/etc/virtual/azinforge.com/quota \
/etc/virtual/azinforge.com/limit \
/etc/virtual/azinforge.com/filter.conf \
/etc/virtual/azinforge.com/autoresponder.conf \
/etc/virtual/azinforge.com/vacation.conf \
/etc/virtual/azinforge.com/reply \
root@185.50.38.153:/etc/virtual/azinforge.com/
```

`-av` انتقال با حفظ metadata و خروجی تفصیلی است؛ خطوط میانی تنظیمات موردنظر و خط آخر مقصد را تعیین می‌کنند.

انتقال مرحله دوم، مطابق نتیجه مشاهده‌شده (بدون DKIM):

```bash
rsync -av --backup --suffix=.before-migration \
-e 'ssh -p 3031' \
/etc/virtual/azinforge.com/passwd \
/etc/virtual/azinforge.com/passwd_alt \
/etc/virtual/azinforge.com/filter \
/etc/virtual/azinforge.com/filter.conf \
root@185.50.38.153:/etc/virtual/azinforge.com/
```

`--backup --suffix` نسخه قبلی فایل جایگزین‌شده را با پسوند مشخص حفظ می‌کند. وجود passwd.before-migration، passwd_alt.before-migration و filter.before-migration در مقصد تأیید شد. بکاپ مستقل خارج از سرور هنوز تأیید نشده است. فایل‌های حاوی هش باید با دسترسی محدود نگهداری شوند؛ پس از تثبیت پروژه نسخه‌های پشتیبان داخل مسیر فعال به محل امن منتقل شوند. هیچ هش یا کلید خصوصی در این مستند درج نشده است.

انتقال هش‌ها با وجود ریسک حل‌نشده اعتماد مقصد، به درخواست کاربر انجام شد؛ باقی ماندن داده در مبدأ ریسک افشا را رفع نمی‌کند. پس از بررسی امنیت، در صورت احتمال افشا، تغییر هماهنگ‌شده رمزها لازم است.

### صندوق سیستمی

```bash
rsync -avH --chown=azinforg:mail -e 'ssh -p 3031' \
/home/azinforg/Maildir/ \
root@185.50.38.153:/home/azinforg/Maildir/
```

صندوق سیستمی با مالکیت یکسان منتقل شد. حجم مبدأ 348K و مقصد 212K بود؛ اختلاف تخصیص بلوک می‌تواند علت باشد، اما تطبیق checksum ثبت نشده است. انتقال فایل passwd رمز PAM/حساب لینوکسی را تغییر نمی‌دهد.

## 7. رخداد DirectAdmin و CSP

### خط زمانی (UTC، 2026-12-03)

| زمان | رخداد |
|---|---|
| 05:44:01 | Cron: update_diradm و CSPUpdate self-update |
| 05:44:02 | توقف عادی DirectAdmin |
| 05:44:04 | توقف checkstatus و cspdaemon؛ خروج cspdaemon با کد 1 |
| 05:44:05 | راه‌اندازی مجدد checkstatus و cspdaemon |
| 05:44:12 | پایان update_diradm |
| 05:59:06 به بعد | تلاش راه‌اندازی DA، خطای 127 و restart خودکار |

خطای مستقیم:

```text
/usr/local/directadmin/directadmin: error while loading shared libraries: /opt/csp/da/socket1.so.1: cannot open shared object file: No such file or directory
```

- `/opt` خالی و زمان تغییر آن 05:44 است؛ `/opt/csp` وجود ندارد.
- فایل socket1.so.1 در جست‌وجوی پارتیشن سیستم پیدا نشد.
- هش DirectAdmin با مستند 05 یکسان است: `3846d0fa38b8b607de6fc0579a558430a1adf17ccfe2cd22082e0a5fb0a2d028`؛ این اصالت رسمی را اثبات نمی‌کند.
- فایل cspdaemon در 05:44 تغییر کرده است. فایل‌های CSP بررسی‌شده متعلق به RPM نیستند.
- checkstatus و cspdaemon فعال؛ cspdafwd دارای پردازه فعال اما Unit آن not-found است.
- `/var/lib/csp` و `/usr/local/csp` باقی مانده‌اند.
- فضای سیستم کافی؛ Exim و Dovecot فعال.
- هیچ مدرک مستقیمی مبنی بر اینکه Rsync عامل حذف کتابخانه بوده وجود ندارد. محتمل‌ترین عامل عملیات خودکار CSP است؛ علت دقیق حذف هنوز اثبات نشده است.

### Cronهای مشاهده‌شده

```text
/etc/cron.d/CSPDirectADM: 44 * * * * root /usr/bin/update_diradm &>/dev/null
/etc/cron.d/CSPDirectADM: @reboot root /usr/bin/update_diradm &>/dev/null
/etc/cron.d/CSPDirectADM: 24 * * * * root /usr/bin/CSPUpdate -u DirectADM &>/dev/null
/etc/cron.d/CSPUpdate: 44 * * * * root /usr/bin/CSPUpdate self-update &>/dev/null
/etc/cron.d/CSPUpdateFallback: 39 * * * * root /usr/bin/CSPUpdateFallback -u CSPUpdateV2 &>/dev/null ; /usr/bin/CSPUpdate -u CSPUpdateFallback &>/dev/null
```

این خطوط شواهد هستند، نه دستور اجرا. دو عملیات در دقیقه 44 هم‌زمان‌اند؛ تداخل احتمالی است نه علت اثبات‌شده. Crontab شخصی root خالی بود.

### اقدامات انجام‌شده

```bash
systemctl stop directadmin
systemctl is-active exim dovecot
```

خط اول چرخه restart پنل را متوقف کرد؛ خط دوم فعال بودن دو سرویس ایمیل را تأیید کرد. تیکت به ایران‌سرور طبق اعلام کاربر ارسال شده است. تعمیر یا پاسخ پشتیبانی هنوز ثبت نشده. Roundcube پیش از رخداد بالا آمده بود؛ اجرای دقیق Build آن در خروجی ثبت نشده، بنابراین ارتباط غیرمستقیم احتمالی آن را نمی‌توان قطعی رد کرد.

**احتیاط:** از اجرای مجدد اسکریپت‌های ناشناخته CSP، ریبوت بدون برنامه، نصب مجدد، فرمت یا دستکاری لایسنس اجتناب شود. اصالت نصب و مسیر به‌روزرسانی باید مستقل تأیید شود. حفاظت از داده و بکاپ خارج از سرور ضروری است.

## 8. اعتبارسنجی Dovecot و Exim

روی مقصد:

```bash
wc -l /etc/virtual/azinforge.com/passwd
cut -d: -f1 /etc/virtual/azinforge.com/passwd |
while read -r account; do
    if doveadm user "$account@azinforge.com" >/dev/null 2>&1; then
        echo "OK: $account"
    else
        echo "ERROR: $account"
    fi
done
```

`wc -l` شمارش سطرها؛ `cut` استخراج نام بدون هش؛ حلقه `while` بررسی UserDB هر حساب؛ شرط `if` نتیجه موفق/ناموفق را چاپ می‌کند. هر 37 ورودی OK بودند. این تست احراز هویت با رمز نیست.

```bash
doveadm user sales@azinforge.com
doveadm quota get -u sales@azinforge.com
```

دستور اول UID/GID و مسیر مؤثر صندوق را نمایش می‌دهد؛ دوم مصرف و محدودیت صندوق را بررسی می‌کند. نتیجه: UID 1004، GID 12، مسیر صحیح sales/Maildir، Quota نامحدود، STORAGE=74177327 (KiB، حدود 70.74 GiB) و MESSAGE=43733.

```bash
exim -bt sales@azinforge.com
grep -Fx 'azinforge.com' /etc/virtual/domains
exim -bF /etc/virtual/azinforge.com/filter < /dev/null
```

اولی مسیریابی بدون ارسال، دومی تطبیق دقیق دامنه در فهرست محلی، سومی تست اولیه فیلتر با ورودی خالی است.

نتیجه مسیریابی:

```text
sales@azinforge.com
  router = lookuphost, transport = remote_smtp
  host mail.azinforge.com [5.182.44.182] MX=10
```

دامنه در `/etc/virtual/domains` وجود دارد اما Router خروجی انتخاب شده است. علت هنوز مشخص نیست؛ نباید فرض شود صرفاً Local Mail Server غیرفعال است. تست فیلتر بدون خطای گزارش‌شده بود، اما ورودی خالی هیچ قانون مؤثری را فعال نکرد و صحت عملکرد واقعی را اثبات نمی‌کند. دستور `exim -bP domainlist local_domains` خطای Syntax داشت.

## 9. نقطه ادامه پروژه – دستورات پیشنهادی (هنوز خروجی ندارند)

روی مقصد:

```bash
exim -bP +local_domains
exim -bP router lookuphost
grep -nE 'local_domains|/etc/virtual/domains' /etc/exim.conf
exim -d+route -bt sales@azinforge.com 2>&1
```

- خط 1: تعریف فهرست مؤثر دامنه‌های محلی.
- خط 2: تنظیمات Router انتخاب‌شده.
- خط 3: خطوط مرتبط در فایل کانفیگ همراه شماره خط.
- خط 4: Debug تصمیم مسیریابی بدون ارسال پیام؛ stdout و stderr با هم نمایش داده می‌شوند.

این بررسی‌ها خواندنی هستند. خروجی Debug ممکن است اطلاعات حساس محیط را نشان دهد؛ قبل از اشتراک‌گذاری بررسی شود. فعلاً تنظیمات مسیریابی یا DNS تغییر نکند.

## 10. چک‌لیست نهایی

- [x] انتقال اولیه 176G و مشاهده 36 دایرکتوری صندوق.
- [x] انتقال تنظیمات و 37 ورودی passwd.
- [x] انتقال Maildir سیستمی.
- [x] اصلاح مالکیت 1004:12 در هر دو سرور.
- [x] شناسایی 37 ورودی توسط Dovecot.
- [x] Dry-run اختلاف‌های پس از انتقال اولیه.
- [x] تشخیص خطای مستقیم DA و ارسال تیکت.
- [ ] رفع و تأیید پایداری DirectAdmin با نصب و لایسنس معتبر؛ بررسی ریسک امنیتی و SELinux.
- [ ] تهیه و آزمون بکاپ مستقل؛ بررسی تمامیت داده و checksum.
- [ ] تشخیص و اصلاح مسیریابی Exim در زمان مناسب.
- [ ] تطبیق quota صندوق‌ها، فیلترها با پیام واقعی، Sieve و خواندن پیام‌های فشرده.
- [ ] آزمون رمز واقعی، IMAP UID/UIDVALIDITY، POP UIDL و Outlook؛ نام‌های TLS قبلی نیز بررسی شوند.
- [ ] تولید DKIM جدید و ثبت رکورد DNS با Selector صحیح؛ بررسی SPF، DMARC و PTR.
- [ ] تست SMTP AUTH و ارسال/دریافت خارجی واقعی.
- [ ] Delta Sync نهایی با کنترل نویسنده‌ها، بررسی فایل‌های اضافی/تغییر flags و جلوگیری از پیام تکراری؛ حذف واقعی بدون بررسی و بکاپ انجام نشود.
- [ ] برنامه Cutover/Rollback، تغییر MX با مجوز، کنترل صف و همگام‌سازی پیام‌های دیررس.

**نقطه توقف:** عیب‌یابی Router Exim در مقصد و انتظار پاسخ تیکت. MX همچنان به مبدأ اشاره دارد؛ سرویس‌های مبدأ نباید بدون برنامه توقف تغییر کنند. انتقال اصلی موفق گزارش شده ولی آمادگی تولید هنوز تأیید نشده است.

## 11. حدود شواهد

این گزارش بر اساس خروجی‌های ارسالی کاربر و گفتگو در 2026-12-03 تنظیم شده است. برخی بلوک‌های دستوری بازسازی رویه مطابق نتیجه مشاهده‌شده‌اند، نه لاگ قطعی اجرای همه دستورات. موفقیت UserDB، اندازه دیسک و تعداد فایل‌ها جایگزین آزمون رمز، checksum و UIDL نیست. وضعیت‌های باز عمداً انجام‌شده علامت نخورده‌اند.
