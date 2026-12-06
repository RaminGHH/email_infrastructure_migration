# 14 — Mail Migration Cutover & Post-Migration

تاریخ: 2026-12-03 | دامنه: `azinforge.com` | ادامه گزارش 13

## 1. خلاصه وضعیت

مهاجرت اصلی ایمیل انجام شده است. DNS، تحویل محلی مقصد، SSL سه نام ایمیل و ارسال به Gmail تأیید شده‌اند. اقدامات تکمیلی شامل محدود کردن ورود به صندوق‌های قدیمی، بررسی Duplicate و پایش تحویل پیام‌ها باقی مانده‌اند.

| مشخصات | مبدأ | مقصد |
|---|---|---|
| نام عملیاتی | host-01 (hostname خروجی: myserver) | af-emails |
| IPv4 | 5.182.44.182 | 185.50.38.153 |
| Dovecot | 2.3.20 | 2.4.5 |
| کاربر DirectAdmin | azinforg | azinforg |
| SSH مقصد | — | root، پورت 3031 |

انتقال اولیه حدود 176 GiB، 36 صندوق مجازی و یک ورودی سیستمی، تنظیمات، هش رمزها و Sieve قبلاً انجام شد. احراز هویت با رمز قبلی و UIDL نمونه موفق بود. امنیت مقصد پس از بازیابی DirectAdmin توسط کاربر تأیید شد؛ جزئیات فنی تعمیر پشتیبانی در دست نیست.

## 2. DNS و احراز اصالت ایمیل

DNS خارجی روی CDN ایران‌سرور است. رکوردهای A زیر به مقصد منتقل شدند و خروجی DNS گوگل هر سه را تأیید کرد:

| نام | مقدار | TTL تنظیم موردنظر |
|---|---|---|
| mail.azinforge.com | 185.50.38.153 | 120 |
| pop.azinforge.com | 185.50.38.153 | 120 |
| smtp.azinforge.com | 185.50.38.153 | 120 |

MX بدون تغییر: `10 mail.azinforge.com.`. رکوردهای وب‌سایت اصلی تغییر نکردند. PTR مقصد: `af-emails.azinforge.com.`

SPF نهایی:

```text
v=spf1 a mx ip4:51.91.113.250 ip4:5.182.44.182 ip4:185.50.38.153 include:_spf.google.com -all
```

رکورد SPF در نخستین ارسال Gmail وجود نداشت (NONE)؛ مجدداً در CDN ثبت شد و کاربر PASS را تأیید کرد. دو رکورد Google Verification باید حفظ شوند.

DKIM: کلید جدید روی مقصد تولید شد، Selector مقصد `x2026` و Selector مبدأ `x` است. رکورد قدیمی حفظ شد. دستورات اصلی روی مقصد:

```bash
da config-set dkim_selector x2026
da build exim_conf
/usr/local/directadmin/scripts/dkim_create.sh azinforge.com nodns
```

این دستورات به ترتیب تنظیم Selector، بازسازی تنظیمات Exim و تولید کلید بدون تغییر DNS محلی هستند. کلید قبلاً تولید شده است؛ این دستورات برای ثبت تاریخچه‌اند و نباید بی‌دلیل تکرار شوند. تغییر Selector سراسری است.

DMARC بدون تغییر:

```text
v=DMARC1; p=quarantine; rua=mailto:admin@azinforge.com; ruf=mailto:admin@azinforge.com; adkim=s; aspf=s; pct=100
```

ارسال از support به Gmail از IP جدید ظرف 2 ثانیه انجام شد. DKIM و DMARC از ابتدا PASS و SPF پس از اصلاح DNS PASS شد.

## 3. آخرین Delta Sync پیش از Cutover

روی host-01 اجرا شد:

```bash
rsync -aHi --stats --chown=azinforg:mail \
-e 'ssh -p 3031' \
/home/azinforg/imap/azinforge.com/ \
root@185.50.38.153:/home/azinforg/imap/azinforge.com/
```

`-aHi` حفظ مشخصات و hardlink و نمایش تغییرات؛ `--stats` آمار؛ `--chown` مالکیت مقصد؛ `-e` انتقال SSH. بدون `--delete`.

| شاخص | نتیجه |
|---|---:|
| تعداد موارد | 118259 |
| فایل معمولی | 111854 |
| فایل جدید | 1 |
| فایل منتقل‌شده | 5 |
| حجم کل منطقی | 188325683387 bytes |
| حجم فایل‌های نیازمند انتقال | 333220 bytes |
| حذف | 0 |

پیام جدید مربوط به admin بود. صندوق سیستمی نیز در مرحله قبلی Delta Sync شد (تأیید کاربر). تعداد فایل‌های اضافی در dry-run دارای delete گزارش نشد؛ بنابراین حذف انجام نشد.

**پس از Cutover از Rsync کامل یا --delete استفاده نشود؛ مقصد عملیاتی است.**

## 4. SSL با HTTP-01

گواهینامه اولیه مقصد فقط hostname را پوشش می‌داد و سه نام ایمیل خطای 62 داشتند. روش انتخابی: تغییر DNS و سپس صدور HTTP-01، بدون وابستگی جدید به ACME-DNS.

تست‌های مبدأ نشان داد pop و smtp فایل Challenge را می‌خوانند اما mail پس از Redirect به HTTPS خطای 404 داشت. تغییر پیکربندی Apache مبدأ انجام نشد؛ مسیر صدور قبل از Cutover کنار گذاشته شد. فایل‌های آزمایشی احتمالی باید فقط پس از شناسایی دقیق پاک شوند.

در DirectAdmin کاربر azinforg، SSL Certificates → ACME settings: Wildcard غیرفعال، External DNS provider بدون انتخاب، Let's Encrypt. فهرست Provisioning شامل mail/pop/smtp بود. سپس روی مقصد:

```bash
da taskq --run 'action=rewrite&value=letsencrypt&domain=azinforge.com'
```

اجرای task در 10:18:14 UTC آغاز و در 10:18:15 پایان یافت. تست واقعی:

```bash
for pair in mail:993 pop:995 smtp:465; do
    host="${pair%:*}.azinforge.com"
    port="${pair#*:}"
    openssl s_client -connect 185.50.38.153:$port \
    -servername "$host" -verify_hostname "$host" \
    </dev/null 2>&1 | grep -E 'subject=|Verify return code'
done
```

هر سه `subject=CN=mail.azinforge.com` و `Verify return code: 0 (ok)` داشتند. حلقه نام و پورت هر سرویس را استخراج و تطابق TLS را بررسی می‌کند.

تمدید خودکار HTTP-01 در عمل هنوز آزموده نشده؛ SSL مستقل af-emails نیز پس از صدور دوباره بررسی شود. تمام 7 پورت ایمیل روی مقصد Listen بودند؛ دسترسی خارجی همه پورت‌ها جداگانه تأیید نشده است.

## 5. مسیریابی و صف Exim

مقصد پس از تغییر DNS:

```text
sales@azinforge.com
  router = virtual_mailbox, transport = dovecot_lmtp_udp
```

دو پیام قدیمی سیستمی در صف مقصد برای hostname قبلی وجود داشتند؛ بعداً `exim -bpc` مقدار صفر نشان داد. روش دقیق تخلیه صف گزارش نشده است.

روی مبدأ، حتی بعد از تغییر DNS، Router هنوز virtual_user بود. با بکاپ و حذف فقط سطر دامنه از فهرست محلی اصلاح شد:

```bash
cp -a /etc/virtual/domains /root/virtual-domains.before-cutover
sed -i '/^azinforge\.com$/d' /etc/virtual/domains
exim -bt sales@azinforge.com
grep -Fx 'azinforge.com' /etc/virtual/domains
systemctl is-active exim dovecot
```

خط اول بکاپ؛ خط دوم حذف دقیق سطر دامنه، نه سایر دامنه‌ها؛ خط سوم تست مسیر؛ خط چهارم تأیید خروج دامنه؛ خط آخر سلامت سرویس‌ها.

نتیجه تأییدشده: `lookuphost / remote_smtp` به `mail.azinforge.com [185.50.38.153] MX=10`، grep بدون خروجی و هر دو سرویس active.

این تغییر مسیر ارسال محلی را اصلاح می‌کند، ولی پذیرش SMTP خارجی روی IP قدیمی را تضمین نمی‌کند؛ ممکن است گیرندگان به دلیل ACL رد شوند. پایداری تغییر در بازسازی DirectAdmin باید بررسی شود.

## 6. پیام جامانده و Duplicate

در بررسی فایل‌های پیام بعد از 10:03 UTC دو مورد شناسایی شد: admin در آخرین Sync منتقل شده بود؛ commercial پس از آن روی مبدأ دریافت شد. جست‌وجوی Message-ID در مقصد بدون نتیجه و با exit code صفر بود. پیام commercial با Rsync تک‌فایل منتقل شد:

```bash
rsync -av --ignore-existing --chown=azinforg:mail \
-e 'ssh -p 3031' \
/home/azinforg/imap/azinforge.com/commercial/Maildir/new/1796292971.M490998P11805.myserver,S=41863,W=42424 \
root@185.50.38.153:/home/azinforg/imap/azinforge.com/commercial/Maildir/new/
```

خروجی انتقال 41863 بایت فایل را تأیید کرد. `--ignore-existing` از بازنویسی فایل هم‌نام جلوگیری می‌کند. کاربر موفقیت را اعلام کرد؛ خروجی جست‌وجوی بعد از انتقال در دست نیست.

در جست‌وجوی اولیه commercial، Dovecot تعداد زیادی هشدار `Fixed a duplicate` داد و فایل‌ها را rename کرد. احتمالاً ناشی از تغییر Flag پیام‌ها بین Syncها بدون حذف نسخه قدیمی است؛ برابری محتوا ثابت نشده. Journal فقط 2 هشدار داشت و شمارش جامع نیست. حذف خودکار، deduplicate یا پاک کردن index/uidlist انجام نشود تا بررسی و بکاپ مناسب انجام شود.

## 7. نقطه توقف: محدود کردن ورود روی host-01

**پیشنهاد شده ولی اجرای آن هنوز تأیید نشده است.** ساختار Dovecot 2.3 مبدأ:

```text
!include_try conf/custom_passdb.conf
passdb shadow (username_filter = !*@*)
passdb passwd-file (/etc/virtual/%d/passwd)
passdb passwd-file (/etc/virtual/%d/passwd_alt)
```

مسیر custom_passdb قبل از سایر passdbها خوانده می‌شود. ابتدا وجود فایل سفارشی را بررسی کنید؛ اگر موجود است آن را بازنویسی نکنید.

```bash
ls -l /etc/dovecot/conf/custom_passdb.conf
```

طرح قبلی برای ایجاد deny list از نام کاربران (بدون هش رمز) و اضافه کردن passdb منع ورود:

```bash
awk -F: '{print $1 "@azinforge.com"}' \
/etc/virtual/azinforge.com/passwd > /etc/dovecot/deny-azinforge
chmod 644 /etc/dovecot/deny-azinforge
wc -l /etc/dovecot/deny-azinforge
```

انتظار 37 ورودی. پیش از اجرا، فرمت معتبر فایل passwd-file برای نسخه 2.3 و نبود تنظیم سفارشی موجود بررسی شود. طرح بلاک پیشنهادی:

```text
passdb {
  driver = passwd-file
  args = /etc/dovecot/deny-azinforge
  deny = yes
}
```

مسیر پیشنهادی: `/etc/dovecot/conf/custom_passdb.conf`. پس از اعتبارسنجی، فقط روی مبدأ:

```bash
doveconf -n >/dev/null && systemctl reload dovecot
systemctl is-active dovecot
doveadm auth test sales@azinforge.com
```

تست با رمز صحیح باید روی مبدأ fail و روی مقصد success باشد. یک اکانت از دامنه دیگر نیز برای عدم اختلال تست شود. ورود بدون دامنه، نشست‌های قبلی، Webmail و SMTP مستقل Exim هنوز پوشش داده نشده‌اند. برای rollback فقط فایل سفارشی ایجادشده در این مرحله غیرفعال و Dovecot reload شود؛ تنظیم موجود قبلی نباید حذف شود.

## 8. چک‌لیست نهایی

- [x] انتقال اصلی داده‌ها و تنظیمات، مالکیت، تست رمز و UIDL نمونه
- [x] DNS سه نام ایمیل، PTR، SPF/DKIM/DMARC PASS
- [x] SSL سرویس‌های mail/pop/smtp، مسیریابی مقصد
- [x] انتقال تک‌پیام جامانده شناسایی‌شده
- [x] اصلاح مسیر تحویل محلی مبدأ و تأیید سلامت Exim/Dovecot
- [ ] تکمیل تست دریافت Gmail، ارسال داخلی، Outlook و Roundcube با اکانت عملیاتی (نتایج کامل گزارش نشده)
- [ ] تأیید SSL hostname مستقل و تمدید HTTP-01
- [ ] محدود کردن ورود کاربران به صندوق‌های قدیمی و تست سایر دامنه‌ها
- [ ] کنترل SMTP ورودی به IP قدیمی و پیام‌های جدید احتمالی، شامل صندوق سیستمی
- [ ] تأیید پایداری تنظیم Local Mail Server در DirectAdmin مبدأ
- [ ] بررسی Duplicate با روش غیرمخرب و بکاپ مستقل
- [ ] پایش 48–72 ساعت و نگهداری داده‌های مبدأ حداقل 7 روز؛ حذف فقط پس از تأیید مستقل
- [ ] حذف IP قدیمی از SPF فقط پس از اطمینان از عدم نیاز دیگر سرویس‌ها

سرور host-01 نباید خاموش شود؛ دامنه‌ها و سرویس‌های دیگر روی آن باقی می‌مانند. هیچ صندوقی از مبدأ حذف نشده است. مهاجرت اصلی عملیاتی است، اما پایان کامل اعتبارسنجی و پاکسازی هنوز تأیید نشده است.
