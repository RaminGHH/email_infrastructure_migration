# گزارش فنی مهاجرت زیرساخت ایمیل آذین فورج

**تاریخ ثبت:** ۳ دسامبر ۲۰۲۶ | **دامنه:** `azinforge.com`

**وضعیت:** مهاجرت عملیاتی انجام شده؛ اعتبارسنجی نهایی، تمدید خودکار SSL و پایش همچنان باز هستند. این گزارش بر مبنای خروجی‌ها و تأییدهای ارائه‌شده در گفتگو است، نه بازرسی مستقل سرورها.

## ۱. مشخصات زیرساخت

| مشخصه | مبدأ | مقصد |
|---|---|---|
| نام سرور | host-01 (myserver) | af-emails.azinforge.com |
| IP | 5.182.44.182 | 185.50.38.153 |
| سیستم عامل | CentOS 7 | AlmaLinux 10.3 |
| کنترل پنل | DirectAdmin (CLI با محدودیت glibc) | DirectAdmin 1.713 |
| Dovecot | 2.3.20 | 2.4.5 |
| Exim | — | 4.100.1 |
| SSH مقصد | — | 3031 |
| حساب اصلی | azinforg | azinforg |
| UID حساب | 1004 | 1004 |
| مالکیت صندوق مجازی | 1004:12 | 1004:12 |

مبدأ نزدیک ۹۷٪ ظرفیت دیسک داشت؛ به همین دلیل از ساخت آرشیو حجیم محلی اجتناب شد. مقصد دارای پارتیشن XFS /home با ظرفیت حدود ۴۲۰ GiB بود؛ پس از انتقال حدود ۱۸۴G مصرف و ۲۳۷G فضای آزاد گزارش شد.

## ۲. محدوده و انتقال داده‌ها

- ۳۶ حساب مجازی و یک حساب سیستمی (۳۷ ورودی passwd).
- انتقال اولیه 188244030946 بایت (حدود 175.3 GiB، به‌صورت تقریبی ۱۷۶ گیبی‌بایت) و 111786 فایل عادی.
- مسیرهای `/home/azinforg/imap/azinforge.com/` و `/home/azinforg/Maildir/` منتقل شدند.
- دامنه `azinforge2.com` و حساب `/home/azinfor1` خارج از محدوده بودند.
- فایل‌های passwd، passwd_alt، aliases، quota، limit، filter/filter.conf، autoresponder، vacation، reply و Sieve در محدوده انتقال بودند. هش passwd برابر گزارش شد؛ passwd_alt متفاوت بود. ورود با رمز قبلی برای نمونه موفق بود.
- ۳۷ حساب با `doveadm user` بررسی شدند. سه حساب develop، commercial4 و azinforg در هر دو سمت خالی گزارش شدند.
- مالکیت شش فایل/لینک دارای UID نادرست اصلاح شد.
- آخرین انتقال افزایشی حدود ۱۰:۰۳ UTC انجام شد؛ پنج فایل منتقل شد، از جمله پیام جدید admin. یک پیام commercial که بعد از Cutover روی مبدأ رسید جداگانه منتقل شد.

نمونه الگوی انتقال از مبدأ (صرفاً مستند تاریخی؛ پس از Cutover دوباره اجرا نشود):

```bash
rsync -aHi --chown=azinforg:mail -e 'ssh -p 3031' SOURCE DESTINATION
```

انتقال‌های مکرر بدون `--delete` و هم‌زمان با کار سرویس‌ها موجب ایجاد نسخه‌های تکراری احتمالی شد.

## ۳. سازگاری صندوق‌ها و UIDL

- قالب UIDL مبدأ: `%08Xu%08Xv`؛ مقصد: `%{uid | hex(8)}%{uidvalidity | hex(8)}`.
- آزمون نمونه POP3 موفق گزارش شد. UIDVALIDITY صندوق sales در دو سمت 1528710118 بود؛ UIDهای ابتدایی تطبیق داشتند.
- این آزمون پوشش کامل همه UIDها/UIDLها نیست و تضمین عدم دانلود مجدد تمام پیام‌ها محسوب نمی‌شود.
- صندوق sales سهمیه نامحدود و حدود 43733 پیام و 70.74 GiB حجم منطقی در بررسی اولیه داشت.

## ۴. DNS و احراز اصالت ایمیل

Cutover در ۳ دسامبر ۲۰۲۶ انجام شد.

| رکورد | مقدار نهایی گزارش‌شده |
|---|---|
| mail / pop / smtp (A) | 185.50.38.153 |
| af-emails (A) | 185.50.38.153 |
| MX | 10 mail.azinforge.com. |
| SPF دامنه | `v=spf1 a mx ip4:51.91.113.250 ip4:185.50.38.153 include:_spf.google.com -all` |
| SPF نام سرور | `v=spf1 ip4:185.50.38.153 -all` |
| DKIM | selector: x2026؛ کلید جدید مقصد |
| DMARC | `v=DMARC1; p=quarantine; rua=mailto:admin@azinforge.com; ruf=mailto:admin@azinforge.com; adkim=s; aspf=s; pct=100` |
| PTR مقصد | af-emails.azinforge.com (تأیید قبلی) |

آزمون ارسال به Gmail موفق بود؛ SPF، DKIM و DMARC طبق خروجی/تأیید کاربر PASS شدند. SPF پس از یک وقفه در انتشار DNS بازسازی شد. وجود `a` در SPF ممکن است IP دامنه اصلی را نیز مجاز کند. پاک‌سازی DNS و دامنه آزمایشی mailtest طبق تأیید کاربر انجام شد؛ فهرست نهایی حذف‌ها مستقلاً بررسی نشده است. رکوردهای سایر دامنه‌ها خارج از محدوده‌اند.

## ۵. مسیریابی و Cutover

- Exim مقصد، sales را از مسیر `virtual_mailbox, dovecot_lmtp_udp` تحویل می‌داد.
- دامنه azinforge.com از `/etc/virtual/domains` مبدأ حذف شد (نسخه قبلی در `/root/virtual-domains.before-cutover`). آزمون Exim مسیر `lookuphost remote_smtp mail.azinforge.com [185.50.38.153]` را نشان داد.
- پایداری این تغییر در بازسازی‌های آینده DirectAdmin مبدأ هنوز باید بررسی شود.
- مسدودسازی ورود به صندوق‌های قدیمی طبق تأیید کاربر انجام شد؛ خروجی نهایی پیکربندی ارائه نشده است.
- سرویس‌های سراسری مبدأ برای سایر دامنه‌ها متوقف نشدند.
- صف قدیمی مقصد طبق تأیید کاربر به صفر رسید.

## ۶. رفع اختلال DirectAdmin

در ۳ دسامبر حدود 05:44 UTC پس از به‌روزرسانی مؤلفه ثالث CSP، فایل `/opt/csp/da/socket1.so.1` در دسترس نبود و DirectAdmin با خطای 127 مواجه شد. Exim و Dovecot فعال بودند. موضوع به ارائه‌دهنده گزارش شد و دسترسی پورت 2222 بازگشت. سلامت و امنیت توسط کاربر تأیید شد؛ ممیزی امنیتی مستقل انجام نشده است.

## ۷. گواهینامه‌های TLS

- گواهینامه دامنه با ACME/HTTP-01 صادر شد؛ آزمون TLS برای mail:993، pop:995 و smtp:465 با نتیجه معتبر گزارش شد.
- گواهینامه نام سرور قبلاً با DNS-01 تنظیم شده بود. Apache در بررسی اولیه روی 443 گواهینامه af-emails را ارائه می‌کرد؛ SAN آن تنها af-emails.azinforge.com بود.
- تمدید خودکار هر دو گواهینامه هنوز نیازمند بررسی است.

## ۸. رفع مشکل Webmail

1. HTTPS وب‌میل ابتدا خطای عدم مطابقت SAN داشت؛ HTTP پاسخ 200 می‌داد.
2. VirtualHost زیردامنه mail وجود نداشت. محدودیت `nsubdomains=0` با تغییر به 1 و ایجاد زیردامنه رفع شد. PHP کاربر خاموش باقی ماند.
3. HTTPS پس از ایجاد VirtualHost پاسخ HTTP/2 200 و Cookie دارای secure داد.
4. `webapps_ssl=1` از قبل برقرار بود؛ برای اجبار HTTPS کافی نبود.
5. قوانین Rewrite در CUSTOM3 قرار گرفت و در هر چهار VirtualHost دیده شد، اما درخواست مستقیم HTTP همچنان 200 می‌داد. علت قطعی اجرا نشدن Rewrite مشخص نشد.
6. مسیر واقعی Roundcube: `/var/www/webapps/roundcubemail-1.7.6-sZBI/`؛ لینک `/var/www/html/roundcube` به public_html اشاره می‌کرد.
7. فایل تنظیمات `config/config.inc.php` با مالک webapps:webapps و مجوز 440 بود. تنظیم `$config['force_https'] = true;` اعمال شد؛ کاربر موفقیت را تأیید کرد.
8. حذف CUSTOM3 و ثبت تنظیم در CustomBuild طبق تأیید کاربر انجام شد. محتوا و مسیر قالب سفارشی مستقلاً بازبینی نشده و باید با نسخه نصب‌شده تطبیق داده شود.
9. دستور `da build rewrite_confs` نیز اجرا شد و خروجی بازسازی IP و Apache بدون خطای مشهود بود.

تنظیم Roundcube تمام دسترسی‌های HTTP به برنامه را تحت تأثیر قرار می‌دهد، نه صرفاً mail. مسیرهای غیر Webmail لزوماً به HTTPS منتقل نمی‌شوند.

## ۹. پاک‌سازی نسخه‌های تکراری

- ۷۳۰ گروه با basename یکسان در بررسی اولیه شناسایی شدند؛ این عدد تعداد قطعی فایل‌های حذف‌شده نیست.
- آزمون SHA256 حساب test: ۱۷ فایل، ۱۳ محتوای یکتا و دو گروه سه‌نسخه‌ای. دو UID اصلی در INBOX تطبیق داشتند.
- پاک‌سازی اولیه با اسکریپت `/root/mail-dedup.py`، مقایسه SHA256 و گروه‌بندی basename در هر صندوق انجام شد/طبق تأیید کاربر خاتمه یافت. اسکریپت گروه‌های دارای چند فایل cur را رد می‌کرد؛ UIDLIST را مستقیماً بررسی نمی‌کرد.
- حفظ تمام UIDها/Flagها تضمین نشده است؛ نسخه‌های تغییرنام‌یافته و گروه‌های مبهم ممکن است باقی مانده باشند. تعداد حذف واقعی در گفتگو ثبت نشد.
- بنا به درخواست کاربر، بکاپ جدید برای حذف ایجاد نشد. دستور حذف اسکریپت و دو لاگ موقت ارائه و خاتمه کار تأیید شد. حذف فایل‌های ایمیل برگشت‌پذیر تضمین‌شده نیست.

## ۱۰. بررسی تمدید خودکار SSL (در انتظار خروجی)

تمام دستورات این بخش روی af-emails و با root اجرا شوند؛ صرفاً خواندنی هستند.

```bash
da config-get letsencrypt
da config-get acme_server_cert_enabled
da config-get acme_cert_lifetime_renew_threshold
systemctl is-active directadmin

for host in mail.azinforge.com af-emails.azinforge.com; do
    echo "===== $host ====="
    openssl s_client -connect "$host:443" -servername "$host" </dev/null 2>/dev/null |
    openssl x509 -noout -subject -issuer -dates
done

D=/usr/local/directadmin/data/users/azinforg/domains
ls -l "$D"/azinforge.com.cert*
grep -Ei '^(ssl|letsencrypt|acme)' "$D/azinforge.com.conf"
ls -l "$D/acme_provider_cert_logs/"
tail -n 40 "$D/acme_provider_cert_logs/azinforge.com.log"
```

در پنل کاربر: SSL Certificates → ACME Settings؛ در پنل Admin: Server Manager → Server TLS Certificate → ACME Settings. فعال بودن ACME و روش اعتبارسنجی بررسی شود. موفقیت صدور قبلی معادل موفقیت تمدید آینده نیست. از تغییر مصنوعی تاریخ یا اجبار تمدید بدون نیاز خودداری شود.

## ۱۱. اقدامات باقی‌مانده

- [ ] تأیید تمدید خودکار SSL دامنه و hostname و دسترسی مسیر HTTP-01.
- [ ] آزمون دریافت خارجی، ارسال داخلی، ورود واقعی Roundcube و عملکرد Outlook.
- [ ] پایش صف‌ها و لاگ‌های هر دو سرور حداقل ۷۲ ساعت؛ بررسی پیام‌های دیررس به IP مبدأ.
- [ ] تهیه بکاپ مستقل و آزمون بازیابی، پیش از حذف داده مبدأ.
- [ ] نگهداری داده مبدأ حداقل ۱۴ روز و تا تأیید بکاپ مستقل (پیشنهاد عملیاتی، نه اقدام انجام‌شده).
- [ ] بررسی پایداری مسیریابی مبدأ در بازسازی DirectAdmin.
- [ ] بررسی UIDL و Duplicateهای باقی‌مانده بدون حذف کورکورانه.
- [ ] کنترل سهمیه‌ها و اعلان‌های DirectAdmin و تنظیم سفارشی Roundcube پس از به‌روزرسانی.

## منابع تکمیلی

- https://docs.directadmin.com/webservices/ssl/ssl-and-letsencrypt-for-domains.html
- https://docs.directadmin.com/webservices/ssl/service-ssls-and-le.html
- https://docs.directadmin.com/webservices/ssl/troubleshooting-letsencrypt.html
- https://docs.directadmin.com/directadmin/general-usage/all-directadmin-conf-values.html

**محرمانگی:** این مستند شامل IP و مسیرهای داخلی است؛ برای استفاده داخلی واحد فناوری اطلاعات مناسب است. هیچ رمز عبور یا کلید خصوصی در آن درج نشده است.
