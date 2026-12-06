# دستورات اجرایی مهاجرت تکمیلی Roundcube — ۵ دسامبر ۲۰۲۶

> آرشیو دستورات همین گفتگو، بدون نسخه‌های ناموفق. دستورات انتقال برای اجرای مجدد روی سرور عملیاتی نیستند. اجرای قطعی ادغام در خروجی‌های گفتگو تأیید نشده است. ابتدا وضعیت فعلی را بررسی کنید.

## ۱. بررسی اولیه — هر دو سرور

```bash
hostname
readlink -f /var/www/html/roundcube
mysql -NBe "SHOW DATABASES;"
mysql -e "SHOW TABLES FROM da_roundcube;"
mysql da_roundcube <<'SQL'
SHOW COLUMNS FROM users;
SHOW COLUMNS FROM contacts;
SHOW COLUMNS FROM identities;
SHOW COLUMNS FROM contactgroups;
SHOW COLUMNS FROM contactgroupmembers;
SHOW CREATE TABLE collected_addresses\G
SHOW CREATE TABLE filestore\G
SHOW CREATE TABLE responses\G
SHOW CREATE TABLE dictionary\G
SHOW CREATE TABLE searches\G
SQL
```

```bash
mysql --table da_roundcube <<'SQL'
SELECT 'Users' AS item, COUNT(*) AS total FROM users WHERE username LIKE '%@azinforge.com'
UNION ALL SELECT 'Contacts', COUNT(*) FROM contacts c JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND c.del=0
UNION ALL SELECT 'Contact groups', COUNT(*) FROM contactgroups g JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND g.del=0
UNION ALL SELECT 'Collected addresses', COUNT(*) FROM collected_addresses a JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com'
UNION ALL SELECT 'Identities', COUNT(*) FROM identities i JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND i.del=0
UNION ALL SELECT 'Signatures', COUNT(*) FROM identities i JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND i.del=0 AND LENGTH(TRIM(i.signature))>0
UNION ALL SELECT 'Display names', COUNT(*) FROM identities i JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND i.del=0 AND LENGTH(TRIM(i.name))>0
UNION ALL SELECT 'User preferences', COUNT(*) FROM users WHERE username LIKE '%@azinforge.com' AND LENGTH(preferences)>0;
SELECT u.user_id,u.username,u.mail_host,u.language,u.created,
 (SELECT COUNT(*) FROM contacts c WHERE c.user_id=u.user_id AND c.del=0) AS contacts,
 (SELECT COUNT(*) FROM collected_addresses a WHERE a.user_id=u.user_id) AS suggestions,
 (SELECT COUNT(*) FROM identities i WHERE i.user_id=u.user_id AND i.del=0) AS identities,
 (SELECT COUNT(*) FROM identities i WHERE i.user_id=u.user_id AND i.del=0 AND LENGTH(TRIM(i.signature))>0) AS signatures,
 COALESCE(LENGTH(u.preferences),0) AS prefs_bytes
FROM users u WHERE u.username LIKE '%@azinforge.com' ORDER BY u.username;
SELECT MAX(OCTET_LENGTH(c.email)) AS max_email_bytes, MAX(OCTET_LENGTH(c.words)) AS max_words_bytes FROM contacts c JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com';
SELECT COUNT(*) AS unqualified_usernames FROM users WHERE username NOT LIKE '%@%';
SELECT 'filestore' AS item,COUNT(*) AS total FROM filestore f JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com'
UNION ALL SELECT 'responses',COUNT(*) FROM responses r JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com'
UNION ALL SELECT 'dictionary',COUNT(*) FROM dictionary d JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com'
UNION ALL SELECT 'searches',COUNT(*) FROM searches s JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com';
SQL
```

```bash
df -h / /home /var/lib/mysql
mysql --table -e "SELECT table_name, ROUND((data_length+index_length)/1024/1024,2) AS size_MB FROM information_schema.TABLES WHERE table_schema='da_roundcube' ORDER BY data_length+index_length DESC;"
```

## ۲. بررسی افزونه‌ها

```bash
# مبدأ
RC=/var/www/html/roundcubemail-1.6.1
# مقصد (به جای خط بالا)
# RC=/var/www/webapps/roundcubemail-1.7.6-sZBI
ls -1 "$RC/plugins"
```

دستور نمایش تنظیمات با ۲۰ خط بعد از plugins عمداً حذف شده است چون اطلاعات محرمانه اتصال را نمایش می‌داد.

## ۳. بکاپ — هر دو سرور

```bash
umask 077
mkdir -p /root/roundcube-migration
chmod 700 /root/roundcube-migration
B="/root/roundcube-migration/$(hostname)-before-$(date +%F-%H%M%S).sql"
mysqldump --single-transaction --quick --hex-blob da_roundcube > "$B" && test -s "$B" && gzip "$B" && gzip -t "$B.gz" && ls -lh "$B.gz"
ls -lh /root/roundcube-migration/*.sql.gz
for f in /root/roundcube-migration/*.sql.gz; do
    gzip -t "$f" && echo "OK: $f"
done
```

## ۴. استخراج و ارسال — فقط مبدأ

```bash
umask 077
DIR=/root/roundcube-migration
mkdir -p "$DIR"
mysqldump --single-transaction --quick --hex-blob da_roundcube users contacts collected_addresses identities contactgroups contactgroupmembers > "$DIR/roundcube-source.sql" && gzip -f "$DIR/roundcube-source.sql" && gzip -t "$DIR/roundcube-source.sql.gz" && ls -lh "$DIR/roundcube-source.sql.gz"
scp -P 3031 /root/roundcube-migration/roundcube-source.sql.gz root@185.50.38.153:/root/roundcube-migration/
```

## ۵. دیتابیس موقت — فقط مقصد

```bash
mysql -e "CREATE DATABASE rc_migration_stage CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"
(
set -o pipefail
gzip -dc /root/roundcube-migration/roundcube-source.sql.gz | mysql rc_migration_stage
) && echo "IMPORT OK"
```

## ۶. تطبیق پروفایل‌ها — مقصد

```bash
mysql --table <<'SQL'
SELECT s.username,s.user_id AS old_id,d.user_id AS new_id,CASE WHEN d.user_id IS NULL THEN 'CREATE' ELSE 'MERGE' END AS action
FROM rc_migration_stage.users s LEFT JOIN da_roundcube.users d ON s.username=d.username AND s.mail_host=d.mail_host
WHERE s.username LIKE '%@azinforge.com' ORDER BY s.username;
SELECT s.username,s.language AS old_language,d.language AS new_language,LENGTH(s.preferences) AS old_prefs,LENGTH(d.preferences) AS new_prefs,SHA2(s.preferences,256)=SHA2(d.preferences,256) AS same_prefs
FROM rc_migration_stage.users s JOIN da_roundcube.users d ON s.username=d.username AND s.mail_host=d.mail_host
WHERE s.username LIKE '%@azinforge.com' ORDER BY s.username;
SELECT TABLE_NAME,ENGINE FROM information_schema.TABLES WHERE TABLE_SCHEMA='da_roundcube' AND TABLE_NAME IN ('users','contacts','collected_addresses','identities');
SQL
mysql -NBe "SELECT username FROM rc_migration_stage.users WHERE username LIKE '%@azinforge.com'" | while IFS= read -r email; do
 if doveadm user "$email" >/dev/null 2>&1; then echo "OK: $email"; else echo "ERROR: $email"; fi
done
```

## ۷. استخراج نام کلیدهای Preferences — مقصد

```bash
mysql -N -B -e "SELECT 'OLD',username,HEX(preferences) FROM rc_migration_stage.users WHERE username LIKE '%@azinforge.com' UNION ALL SELECT 'NEW',username,HEX(preferences) FROM da_roundcube.users WHERE username LIKE '%@azinforge.com';" | php -r '
while (($line=fgets(STDIN)) !== false) {
 $parts=explode("\t",rtrim($line,"\r\n"),3);
 if (count($parts)!==3) continue;
 [$source,$user,$hex]=$parts;
 $raw=@hex2bin($hex);
 $prefs=$raw!==false ? @unserialize($raw,["allowed_classes"=>false]) : false;
 echo $source," | ",$user," | ",is_array($prefs)?implode(", ",array_keys($prefs)):"EMPTY OR INVALID",PHP_EOL;
}'
```

## ۸. اسکریپت ادغام — مقصد

نسخه اصلاح‌شده اسکریپت روی سرور در مسیر `/root/roundcube-migration/migrate.sh` قرار دارد. دستورات زیر برای مراجعه تاریخی هستند. اسکریپت اصلی هنگام اجرا `merge-prefs.php`، `prefs.sql` و `migration.sql` را تولید می‌کند. ابتدا بکاپ و Dry Run، سپس COMMIT انجام می‌دهد. برای مشاهده نسخه واقعی روی سرور:

```bash
cat /root/roundcube-migration/migrate.sh
cat /root/roundcube-migration/merge-prefs.php
cat /root/roundcube-migration/migration.sql
```

فایل `prefs.sql` دارای تنظیمات شخصی کاربران است و نباید منتشر شود.

### دستور اجرای نسخه نهایی (فقط در صورت انجام نشدن مهاجرت)

```bash
bash /root/roundcube-migration/migrate.sh
```

در نسخه اصلاح‌شده هر دو اجرای mysql باید با دیتابیس `da_roundcube` باشند و بخش ادغام پیشنهادها باید از عبارت `address_id=collected_addresses.address_id` استفاده کند.

## ۹. فعال‌سازی HTML — مقصد

دستور ثبت تنظیم سراسری (نسخه آرشیوی با حذف بکاپ تکراری):

```bash
(
set -e
umask 077
RC=/var/www/webapps/roundcubemail-1.7.6-sZBI
CONF="$RC/config/config.inc.php"
CUSTOM=/usr/local/directadmin/custombuild/custom/roundcube
mkdir -p "$CUSTOM"
if [ ! -f "$CUSTOM/config.inc.php" ]; then
    cp -a "$CONF" "$CUSTOM/config.inc.php"
fi
for FILE in "$CONF" "$CUSTOM/config.inc.php"; do
    cp -a "$FILE" "$FILE.bak-$(date +%F-%H%M%S)"
    sed -i '/^\s*\$config\["html_editor"\]/d;
            /^\s*\$config\['"'"'html_editor'"'"'\]/d' "$FILE"
    printf "\n\$config['html_editor'] = 1;\n" >> "$FILE"
    php -l "$FILE"
done
)
```

```bash
grep -n 'html_editor' /var/www/webapps/roundcubemail-1.7.6-sZBI/config/config.inc.php /usr/local/directadmin/custombuild/custom/roundcube/config.inc.php
```

```php
$config['html_editor'] = 1;
```

## ۱۰. کنترل نهایی — مقصد (خواندنی)

```bash
mysql --table da_roundcube <<'SQL'
SELECT 'Users' AS item, COUNT(*) AS total FROM users WHERE username LIKE '%@azinforge.com'
UNION ALL SELECT 'Contacts', COUNT(*) FROM contacts c JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND c.del=0
UNION ALL SELECT 'Suggestions', COUNT(*) FROM collected_addresses a JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com'
UNION ALL SELECT 'Identities', COUNT(*) FROM identities i JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND i.del=0
UNION ALL SELECT 'Signatures', COUNT(*) FROM identities i JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND i.del=0 AND LENGTH(TRIM(i.signature))>0
UNION ALL SELECT 'Display names', COUNT(*) FROM identities i JOIN users u USING(user_id) WHERE u.username LIKE '%@azinforge.com' AND i.del=0 AND LENGTH(TRIM(i.name))>0
UNION ALL SELECT 'Preferences', COUNT(*) FROM users WHERE username LIKE '%@azinforge.com' AND LENGTH(preferences)>0
UNION ALL SELECT 'Persian language', COUNT(*) FROM users WHERE username LIKE '%@azinforge.com' AND language='fa_IR';
SQL
```
