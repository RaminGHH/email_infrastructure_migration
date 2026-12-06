# 07 – SSL/TLS معتبر و تمدید خودکار (Let's Encrypt + ACME-DNS)

**وضعیت:** صدور خودکار DNS-01 در staging و production موفق، گواهینامه معتبر روی 7 پورت تأیید شد. اولین تمدید زمان‌بندی‌شده هنوز مشاهده نشده است.  
**تاریخ:** 2026-12-01

## 1. هدف و معماری

صدور TLS برای hostname سرور و نصب/تمدید از طریق مدیریت داخلی DirectAdmin؛ بدون ساخت دستی TXT در هر دوره و بدون وابستگی به اتصال ورودی HTTP روی پورت 80.

```text
DirectAdmin → LEGO → ACME-DNS API (TXT update)
                         ↑
Let's Encrypt → authoritative DNS → permanent CNAME
                         ↓
              validation of DNS-01
                         ↓
       certificate → DirectAdmin → mail/web services
```

پیش‌نیاز: FQDN و A معتبر، DA سالم و معتبر، ساعت سیستم صحیح، دسترسی خروجی HTTPS و DNS، اختیار تغییر DNS authoritative. سرویس ACME-DNS قابل اعتماد و پایدار برای تولید انتخاب شود؛ endpoint عمومی `auth.acme-dns.io` در این پروژه استفاده شد ولی SLA و پایش تضمین‌شده ندارد. واگذاری CNAME به سرویس ثالث عملاً اختیار پاسخ به challenge و صدور TLS برای آن نام را به آن سرویس می‌دهد؛ انتخاب امنیتی مهمی است.

## 2. بررسی اولیه (Read-only)

```bash
/usr/local/bin/lego --version
/usr/local/bin/lego run --help
/usr/local/bin/lego dnshelp -c acmedns
da config-get ssl
da config-get letsencrypt
da config-get acme_server_cert_enabled
da config-get acme_server_cert_provider
da config-get acme_server_cert_dns_provider
da config-get acme_server_cert_dns_provider_env_file
da config-get acme_server_cert_account
da config-get acme_use_only_system_resolver
da config-get acme_disable_after_failures
```

LEGO 5.5.2 در این پروژه استفاده شد؛ flagها بعد از `run` قرار می‌گیرند. در نسخه‌های دیگر ابتدا help را کنترل کن. فایل env پیش‌فرض مشاهده‌شده `/usr/local/directadmin/conf/ca.dnsprovider` بود. مقدار شکست‌های مجاز 10؛ resolver ابتدا 0 و account خالی بودند.

## 3. مسیر اصلی قابل تکرار: ابتدا staging

### 3.1 انتخاب روش و تعریف متغیرها

اگر HTTP-01 از اینترنت قابل دسترس است، روش داخلی ساده DA مناسب است. اگر API رسمی DNS موجود است، همان provider را در LEGO/DA با حداقل دسترسی استفاده کن. در این پروژه به‌دلیل timeout ورودی 80 و نبود API قابل استفاده ایران‌سرور، CNAME + ACME-DNS انتخاب شد. برای DNS-01 لازم نیست MX یا NS دامنه اصلی تغییر کند.

```bash
# ابتدا متغیرهای README را با مقادیر پروژه واقعی تعریف کن.
ACME_ENDPOINT='https://auth.acme-dns.io' # نمونه آزمایشی؛ برای تولید endpoint قابل اعتماد انتخاب کن
ACME_STORAGE='/root/.lego-acme-dns-accounts.json'
STAGING_DIR='/root/lego-acmedns-staging'
```

```bash
curl -I --connect-timeout 10 --max-time 20 "$ACME_ENDPOINT"
```

پاسخ 404 روی مسیر اصلی API در پروژه مشاهده شد؛ صرفاً ارتباط HTTPS را نشان داد. سپس در صورت نبود حساب، دستور بعد حساب را می‌سازد. اگر حساب قبلی موجود است همان فایل را نگه دار؛ ثبت مجدد می‌تواند مقصد CNAME را عوض کند.

### 3.2 ثبت حساب و صدور آزمایشی (Modify: API و فایل‌های root)

```bash
umask 077
ACME_DNS_API_BASE="$ACME_ENDPOINT" \
ACME_DNS_STORAGE_PATH="$ACME_STORAGE" \
/usr/local/bin/lego run \
  --server=https://acme-staging-v02.api.letsencrypt.org/directory \
  --path="$STAGING_DIR" \
  --email="$ADMIN_EMAIL" \
  --accept-tos \
  --dns acmedns \
  --dns.resolvers=8.8.8.8:53,1.1.1.1:53 \
  --dns.propagation.disable-ans \
  --domains="$HOSTNAME_FQDN"
```

`--dns acmedns` مدیریت TXT را به API واگذار می‌کند؛ `--dns.resolvers` resolverهای عمومی را انتخاب می‌کند؛ `--dns.propagation.disable-ans` بررسی مستقیم authoritative توسط LEGO را غیرفعال می‌کند، نه اعتبارسنجی Let's Encrypt را. این دو flag در پروژه برای مشکل انتشار DNS استفاده شدند؛ در سایر شبکه‌ها با توجه به نیاز و دسترسی انتخاب شوند. staging گواهینامه مورد اعتماد مرورگر صادر نمی‌کند و نباید روی سرویس اصلی نصب شود.

خروجی اولین اجرا در 05:43 UTC:

```text
acme-dns: new account created for "af-emails.azinforge.com".
To complete setup ... provision the following CNAME ...
_acme-challenge.af-emails.azinforge.com. CNAME 6dfc8a5e-042d-48de-919e-cf4cbba30f0a.auth.acme-dns.io.
```

این خطا در اولین ثبت طبیعی بود و حساب ذخیره شد. اگر خطای دیگری مشاهده شد، آن را بررسی کن؛ ادامه دادن با ثبت مکرر لازم نیست.

### 3.3 ایجاد CNAME دائمی (Modify: DNS عمومی)

ابتدا TXT آزمایشی قبلی را فقط در همان نام `_acme-challenge.<hostname>` حذف کن (پس از اطمینان از اینکه challenge فعال دیگری نیست). CNAME نمی‌تواند در همان نام با TXT معمولی هم‌زمان باشد. سپس مقصد واقعی تولیدشده توسط حساب خودت را وارد کن؛ مقدار زیر مختص این پروژه است و نباید در پروژه دیگر کپی شود.

| فیلد | مقدار واقعی |
|---|---|
| Type | CNAME |
| Name نسبی | _acme-challenge.af-emails |
| FQDN | _acme-challenge.af-emails.azinforge.com. |
| Target | 6dfc8a5e-042d-48de-919e-cf4cbba30f0a.auth.acme-dns.io. |
| TTL پیشنهادی در زمان ثبت | 120 |
| Proxy | DNS Only (خاموش) |

```bash
dig @8.8.8.8 +short CNAME "_acme-challenge.$HOSTNAME_FQDN"
dig @1.1.1.1 +short CNAME "_acme-challenge.$HOSTNAME_FQDN"
ls -l "$ACME_STORAGE"
chmod 600 "$ACME_STORAGE"
```

دو dig و ls فقط بررسی‌اند؛ chmod سطح دسترسی فایل credential را محدود می‌کند. کاربر تأیید کرد این مرحله OK بوده است. لاگ بعدی نیز شناسایی CNAME را اثبات کرد. محتویات JSON را چاپ یا به اشتراک نگذار.

### 3.4 تکرار staging بدون دخالت دستی

همان دستور مرحله 3.2 با همان فایل حساب را مجدداً اجرا کن. نتیجه واقعی در 05:47 UTC:

```text
Found CNAME entry. fqdn=_acme-challenge.af-emails.azinforge.com.
The server validated our request. domain=af-emails.azinforge.com
Validations succeeded; requesting certificates.
Server responded with a certificate.
```

فایل‌های `.crt`, `.issuer.crt`, `.key`, `.json` در `/root/lego-acmedns-staging/certificates/` ذخیره شدند. صدور خودکار موفق شد؛ هنوز این مرحله گواهینامه اصلی و نصب DA نیست.

## 4. اتصال به DirectAdmin و صدور اصلی (Modify)

فقط روی DA معتبر و پس از موفقیت staging. تنظیمات قبلی و اطلاعات حساب را امن نگه دار. نام‌های بکاپ واقعی پروژه در زیر ثبت شده‌اند؛ در اجرای مجدد از نام تاریخ‌دار و عدم overwrite بکاپ قدیمی استفاده کن.

```bash
cp -a /usr/local/directadmin/conf/directadmin.conf /root/directadmin.conf.before-acmedns
cp -a "$ACME_STORAGE" /root/acmedns-accounts.backup.json
chmod 600 /root/acmedns-accounts.backup.json
if [ -f /usr/local/directadmin/conf/ca.dnsprovider ]; then
  cp -a /usr/local/directadmin/conf/ca.dnsprovider /root/ca.dnsprovider.backup
fi
```

فایل env قبلی ممکن است credentialهای دیگری داشته باشد؛ پیش از جایگزینی بررسی کن که وابستگی دیگری وجود ندارد. مسیر را با `da config-get acme_server_cert_dns_provider_env_file` تطبیق بده. نمونه عمومی:

```bash
umask 077
cat > /usr/local/directadmin/conf/ca.dnsprovider <<EOF_ENV
ACME_DNS_API_BASE=$ACME_ENDPOINT
ACME_DNS_STORAGE_PATH=$ACME_STORAGE
LEGO_DNS_RESOLVERS=8.8.8.8:53,1.1.1.1:53
LEGO_DNS_PROPAGATION_DISABLE_ANS=true
EOF_ENV
chmod 600 /usr/local/directadmin/conf/ca.dnsprovider
```

در پروژه فعلی دقیقاً endpoint `https://auth.acme-dns.io` و مسیر `/root/.lego-acme-dns-accounts.json` در رویه استفاده شدند. اثر مستقل هر متغیر LEGO در فراخوانی داخلی DA از لاگ کامل تأیید نشده؛ ترکیب تنظیمات عملیاتی نتیجه موفق داشته است. در نسخه جدید help و مستندات همان نسخه را بررسی کن.

```bash
da config-set acme_server_cert_dns_provider acmedns --no-reload
da config-set acme_server_cert_account "$ADMIN_EMAIL" --no-reload
da config-set acme_use_only_system_resolver 1 --no-reload
da config-set acme_server_cert_provider letsencrypt --no-reload
da config-set acme_server_cert_enabled 1 --no-reload
```

این دستورات provider، ایمیل حساب، resolver و مدیریت خودکار TLS را تنظیم می‌کنند. `--no-reload` اعمال فوری reload را متوقف می‌کند. اگر `ssl=0` است، پس از بررسی فایل cert/key و آمادگی پنل، تنظیم `ssl=1` نیز لازم است؛ در پروژه فعلی قبلاً فعال شده بود. سپس:

```bash
systemctl restart directadmin
systemctl is-active directadmin
```

در صورت غیرفعال بودن توقف کن؛ سابقه SIGKILL/لایسنس را در مرحله 05 ببین. پس از تأیید active:

```bash
/usr/local/directadmin/scripts/letsencrypt.sh server_cert
```

این اسکریپت صدور/نصب اصلی توسط DA را فراخوانی می‌کند؛ آن را بی‌دلیل تکرار نکن (rate limit). پیام ثبت‌شده:

```text
Server certificate with domains  has been created successfully
```

نام دامنه در پیام خالی بود؛ بنابراین مستقیماً گواهینامه را بررسی کردیم.

## 5. تأیید گواهینامه و سرویس‌ها (Read-only)

```bash
openssl x509 -in /usr/local/directadmin/conf/cacert.pem \
  -noout -subject -issuer -dates -ext subjectAltName
curl -I --connect-timeout 10 "https://${HOSTNAME_FQDN}:2222/"
```

از `-k` استفاده نکن؛ اعتبار CA و نام دامنه باید بررسی شوند. برای تست تک‌تک سرویس‌ها روی مقصد:

```bash
for port in 2222 443 465 993 995; do
  echo "===== Port $port ====="
  openssl s_client -connect "127.0.0.1:$port" \
    -servername "$HOSTNAME_FQDN" -verify_hostname "$HOSTNAME_FQDN" \
    -verify_return_error </dev/null 2>&1 |
    grep -E 'subject=|issuer=|Verify return code|verify error'
done
for port in 25 587; do
  echo "===== Port $port ====="
  openssl s_client -connect "127.0.0.1:$port" -starttls smtp \
    -servername "$HOSTNAME_FQDN" -verify_hostname "$HOSTNAME_FQDN" \
    -verify_return_error </dev/null 2>&1 |
    grep -E 'subject=|issuer=|Verify return code|verify error'
done
```

خروجی باید صراحتاً `Verify return code: 0 (ok)` باشد؛ اگر grep چیزی نشان نداد، خروجی کامل openssl و exit status را بررسی کن. تست loopback جایگزین تست خارجی نیست.

### نتیجه واقعی production

```text
subject=CN=af-emails.azinforge.com
issuer=C=US, O=Let's Encrypt, CN=YE2
notBefore=Dec  1 04:53:41 2026 GMT
notAfter=Mar  1 04:53:40 2027 GMT
X509v3 Subject Alternative Name:
    DNS:af-emails.azinforge.com
```

`curl` بدون -k، HTTP/2 302 به `/evo/` در 05:53 UTC. همه 7 پورت بالا Verify return code 0 داشتند؛ نصب روی DA، Apache، Exim، Dovecot تأیید شد. FTP TLS مستقلاً آزمایش نشده است. گواهینامه تنها FQDN جدید را پوشش می‌دهد، نه mail.azinforge.com یا دامنه اصلی.

## 6. تمدید خودکار و نگهداری

```bash
da config-get acme_server_cert_enabled
da config-get acme_server_cert_provider
da config-get acme_server_cert_dns_provider
da config-get acme_server_cert_account
```

خروجی واقعی به ترتیب `1`، `letsencrypt`، `acmedns`، `it@azinforge.com`. صدور خودکار staging و production و تنظیمات DA تأیید شده‌اند. DA مدیریت داخلی تمدید را برعهده دارد؛ Cron مستقل برای LEGO نساز. اولین تمدید برنامه‌ریزی‌شده هنوز انجام نشده است؛ موفقیت آینده تضمین نمی‌شود.

- CNAME، فایل حساب و فایل env را حفظ و از credential/کلیدها بکاپ رمزگذاری‌شده مستقل تهیه کن. فایل staging حساب ACME با فایل ACME-DNS فرق دارد.
- تاریخ انقضا را با مانیتورینگ مستقل بررسی کن؛ نمونه check محلی `openssl x509 -checkend 1814400 -noout -in /usr/local/directadmin/conf/cacert.pem` (21 روز). exit status صفر یعنی بیش از این بازه معتبر است. در صورت هشدار علت تمدید را بررسی کن؛ این دستور تمدید نمی‌کند.
- لاگ `journalctl -u directadmin --since '7 days ago'` و وضعیت CNAME و اعتبار TLS خارجی را بررسی کن. پس از اولین renewal تاریخ/serial گواهینامه و TLS سرویس‌ها را ثبت کن. 10 شکست مجاز در تنظیم DA مشاهده شد؛ روی مانیتورینگ شکست اتکا کن، نه تمدید بی‌نهایت.
- برای تولید، endpoint عمومی ACME-DNS را با DNS provider دارای API قابل اعتماد یا ACME-DNS تحت کنترل سازمان جایگزین کردن/ارزیابی ریسک ضروری است. تغییر مسیر فقط با تست staging و برنامه انتقال CNAME انجام شود؛ تا مسیر جدید آماده نشده، delegation فعلی حذف نشود.

## 7. تجربیات و Troubleshooting (مسیرهای ناموفق؛ تکرار لازم نیست)

### HTTP-01

DA در تاریخ 30 نوامبر و 1 دسامبر با timeout connect مواجه شد. Apache محلی 200 داشت و TCP از شبکه شرکت موفق بود، اما در زمان staging هیچ packet TCP 80 در tcpdump مشاهده نشد. شواهد مشکل upstream را محتمل می‌کند، نه علت قطعی. از تکرار بی‌هدف production اجتناب شد.

### گواهینامه Self-signed اولیه

`ssl=0`، `letsencrypt=1` و `acme_server_cert_enabled=0` در ابتدا مشاهده شد. تنظیم مدیریت ACME فعال شد؛ گواهینامه خودامضا از `/usr/local/directadmin/conf/cacert.pem` و کلید از `cakey.pem` موجود بود. بکاپ configهای `/root/directadmin.conf.before-ssl` و `/root/directadmin.conf.before-panel-https` در رویه ثبت شد. `da config-set ssl 1 --no-reload` و restart پنل، HTTPS با self-signed را فعال کرد. تست محلی با `curl -kI --resolve` پاسخ 302 داد؛ Firefox هشدار `MOZILLA_PKIX_ERROR_SELF_SIGNED_CERT` نشان داد. فقط برای تشخیص و پس از تطبیق fingerprint؛ راه‌حل دائمی نبود. اکنون از گواهینامه معتبر استفاده می‌شود.

### DNS-01 دستی و مشکل authoritative

`MANUAL_PROPAGATION_TIMEOUT=600` به تنهایی مشکل را رفع نکرد؛ TXT روی resolverهای عمومی قابل مشاهده بود اما LEGO منتظر ماند. از میان IPهای NS، `@91.247.174.1` ناموفق و `@5.182.45.24` موفق بود. با `--dns.resolvers=8.8.8.8:53,1.1.1.1:53 --dns.propagation.disable-ans` تست دستی staging در 05:34 UTC موفق شد. روش دستی برای تولید انتخاب نشد، چون تمدید خودکار ندارد. رکورد TXT دستی با CNAME دائمی جایگزین شد.

### DNS providerهای دیگر

API رسمی قابل استفاده برای CDN ایران‌سرور در بررسی به‌دست نیامد؛ deSEC از سرور قابل دسترسی بود ولی مسیر دامنه/حساب فراهم نشد. DNSSEC به‌صرف SSL فعال نشد. انتخاب API در پروژه دیگر باید بر اساس کنترل دامنه و پایداری provider باشد.

## 8. Rollback و Gate

در صورت شکست قبل از صدور اصلی، تنظیمات DA و فایل env را از بکاپ مربوطه با برنامه توقف/بازگشت بازیابی کن. اگر گواهینامه معتبر موجود است آن را حذف نکن؛ قبل از تغییر cert/key بکاپ امن جفت کلید و گواهینامه و بررسی سازگاری سرویس‌ها لازم است. تغییر CNAME فقط پس از آماده بودن مسیر جایگزین. شکست آینده در ACME نباید به طور خودکار منجر به غیرفعال کردن HTTPS یا پذیرش self-signed شود.

- [x] staging خودکار و production موفق.
- [x] 7 پورت معتبر؛ CNAME و تنظیمات حساب ثابت.
- [ ] اولین تمدید زمان‌بندی‌شده و مانیتورینگ مستقل تأیید شود.
- [ ] ریسک سرویس عمومی ACME-DNS برای تولید برطرف/پذیرفته شود.

## 9. منابع فنی

- DirectAdmin: https://docs.directadmin.com/webservices/ssl/service-ssls-and-le.html
- تنظیمات DNS provider: https://docs.directadmin.com/changelog/version-1.664.html
- LEGO acmedns: https://go-acme.github.io/lego/dns/acmedns/index.html
- ACME-DNS: https://github.com/acme-dns/acme-dns
- هشدار نگهدارنده درباره سرویس عمومی (3 ژوئن 2026): https://github.com/acme-dns/acme-dns/issues/424
