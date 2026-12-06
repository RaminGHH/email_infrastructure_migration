# 02 – دیسک اختصاصی ایمیل و انتقال /home

**وضعیت پروژه:** انجام شده، با UUID و پس از reboot تأیید شده است.  
**تاریخ ثبت:** 2026-12-01

## 1. هدف

جداسازی داده کاربران و Maildir از دیسک سیستم، استفاده از XFS و mount دائمی با UUID؛ حفظ metadata، مالکیت و فایل‌های موجود `/home`. این مراحل فقط برای مقصد آماده‌سازی‌شده و بدون بار عملیاتی طراحی شده‌اند.

## 2. شناسایی (Read-only)

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,UUID,MOUNTPOINTS,MODEL,SERIAL
findmnt /; findmnt /home
lsblk -f
df -hT / /home
du -sh /home
```

دیسک جدید را با ظرفیت، شناسه پایدار `/dev/disk/by-id/`، سریال و کنسول ارائه‌دهنده تطبیق بده؛ نام sda/sdb پایدار نیست. اگر دیسک دارای فایل‌سیستم یا داده است، توقف و بررسی؛ فرمت مجدد ممنوع تا تأیید.

## 3. ایجاد GPT و XFS (Destructive – فقط دیسک خالی)

نمونه زیر **بازسازی رویه برای پروژه جدید** است، نه متن قطعی همه دستورات تاریخی. در پروژه فعلی GPT و XFS با label HOME ساخته شده و اجرای دوباره نباید انجام شود. ابتدا ابزارها و بکاپ معتبر را بررسی کن.

```bash
# نمونه مسیر؛ حتماً با شناسه واقعی دیسک خالی جایگزین شود.
DISK='/dev/disk/by-id/REPLACE_WITH_VERIFIED_EMPTY_DISK'
lsblk -f "$DISK"
wipefs -n "$DISK"
```

دو دستور آخر بررسی هستند. فقط پس از تطبیق دستی، تأیید خالی بودن و اطمینان از اینکه دیسک سیستم یا mounted نیست، به صورت جداگانه:

```bash
parted "$DISK" --script mklabel gpt mkpart primary xfs 1MiB 100%
udevadm settle
lsblk -f "$DISK"
```

ساخت جدول پارتیشن، اطلاعات قبلی دیسک را از دسترس خارج می‌کند. مسیر پارتیشن ایجادشده را مستقلاً تأیید کن؛ به نام ثابت sda1 اکتفا نکن.

```bash
PART='/dev/disk/by-id/REPLACE_WITH_VERIFIED_NEW_PARTITION'
mkfs.xfs -L HOME "$PART"
blkid "$PART"
```

`mkfs.xfs` مخرب است. از `-f` برای عبور از هشدار فایل‌سیستم موجود استفاده نکن. UUID خروجی را ثبت کن.

## 4. انتقال محتوای /home (Modify)

نیاز به بکاپ مستقل، کنسول و زمان توقف سرویس‌ها داریم. برای سروری که `/home` از قبل mount جداگانه دارد، این رویه مستقیم مناسب نیست و باید برنامه unmount/migration متناسب طراحی شود. ابتدا با `findmnt` و `mountpoint /home` وضعیت را کنترل کن.

```bash
mkdir -p /mnt/newhome
mount -o uquota,pquota "$PART" /mnt/newhome
findmnt /mnt/newhome
rsync -aHAX --numeric-ids /home/ /mnt/newhome/
```

`-a` حفظ metadata، `-H` hardlink، `-A` ACL، `-X` xattr و `--numeric-ids` حفظ شناسه‌های عددی است. مقصد را قبل از کپی بررسی کن. کپی اولیه بکاپ مستقل نیست.

برای کپی نهایی ابتدا فعالیت همه کاربران و سرویس‌های نویسنده (DA، Exim، Dovecot، وب، FTP، cron، پردازه‌های دیگر) را به شکل برنامه‌ریزی‌شده متوقف کن. وضعیت قبل از توقف را ثبت کن؛ در پروژه جدید فهرست را مطابق سرویس‌های واقعی تطبیق بده. پس از توقف:

```bash
rsync -aHAX --numeric-ids /home/ /mnt/newhome/
rsync -aHAXnc --numeric-ids --delete /home/ /mnt/newhome/
```

دستور دوم dry-run و checksum است؛ با وجود `--delete`، گزینه `-n` مانع حذف واقعی است. اگر اختلاف یا فایل اضافه گزارش شد، علت را بررسی کن؛ کورکورانه `--delete` اجرا نکن. قبل از جابه‌جایی، وجود و سلامت فایل‌ها را تأیید کن.

```bash
cp -a /etc/fstab /root/fstab.before-home
umount /mnt/newhome
# فقط اگر /home یک دایرکتوری روی root است و /home.old وجود ندارد:
mv /home /home.old
mkdir /home
```

این دستورات مسیر اصلی را جابه‌جا می‌کنند؛ `/home.old` باید محفوظ بماند. یک سطر در `/etc/fstab` اضافه کن (UUID واقعی را جایگزین کن و از تکرار mountpoint جلوگیری کن):

```fstab
UUID=REPLACE_WITH_REAL_UUID /home xfs defaults,uquota,pquota 0 0
```

```bash
findmnt --verify --verbose
systemctl daemon-reload
mount /home
findmnt /home
df -h /home
rsync -aHAXnc --numeric-ids --delete /home.old/ /home/
restorecon -nRv /home
```

`restorecon -n` فقط گزارش می‌دهد؛ اعمال تغییر label بدون بررسی policy انجام نشود. در صورت اختلاف، قبل از شروع سرویس‌ها علت را رفع کن. سرویس‌هایی را که قبلاً فعال بودند برگردان و پس از تأیید fstab و سلامت کنسول، reboot برنامه‌ریزی‌شده انجام بده. سپس مرحله 03 و 09 را تکرار کن.

## 5. نتیجه واقعی پروژه

| پارامتر | مقدار |
|---|---|
| ظرفیت سیستم | 80 GiB؛ XFS root تقریباً 79 GiB |
| ظرفیت /home | 420 GiB XFS، GPT، label HOME |
| UUID /home | 5ea964f7-7a39-4573-84f2-2ad3063d3beb |
| UUID / | 77345a6f-4480-4570-9c95-a8fb0a7c10d3 |
| نام پارتیشن قبلی /home | /dev/sda1 |
| نام پارتیشن فعلی /home | /dev/sdb1 |
| فضای آزاد /home | 412 GiB (حدود 2% مصرف) |
| فضای آزاد root | 74 GiB (حدود 7% مصرف) |
| کپی | rsync -aHAX --numeric-ids؛ مقایسه checksum بدون اختلاف ثبت شد |
| مسیر قدیمی | /home.old حفظ شده |
| SELinux dry-run | restorecon -nRv /home بدون خروجی ثبت شد |

سطر واقعی fstab:

```fstab
UUID=5ea964f7-7a39-4573-84f2-2ad3063d3beb /home xfs defaults,uquota,pquota 0 0
```

آخرین `findmnt /home`:

```text
/home /dev/sdb1 xfs rw,relatime,attr2,inode64,logbufs=8,logbsize=32k,usrquota,prjquota
```

تغییر sda به sdb پس از بررسی‌ها رخ داد؛ UUID ثابت بود. فضای آزاد برای داده 176 GiB مبدأ کافی به نظر می‌رسد؛ برای staging، بکاپ و رشد داده باید جداگانه ظرفیت‌سنجی شود.

## 6. بازگشت (فقط در صورت خطا)

اگر قبل از ایجاد داده جدید نیاز به بازگشت است: توقف نویسندگان، بررسی mount و داده‌ها، unmount امن، بازگرداندن fstab از نسخه پشتیبان معتبر و بازگرداندن دایرکتوری `/home.old` تحت نظارت کنسول. اگر پس از راه‌اندازی داده جدید نوشته شده، ابتدا آن را مستقل ذخیره و تطبیق بده تا rollback موجب از دست رفتن داده نشود. هیچ `rm -rf` روی home اجرا نکن.

## 7. چک‌لیست

- [x] GPT/XFS و mount با UUID.
- [x] انتقال و بررسی checksum.
- [x] بررسی پس از reboot و تغییر نام دیسک.
- [x] حفظ /home.old (در زمان ثبت).
- [ ] بکاپ مستقل و سیاست حذف کنترل‌شده نسخه قدیمی، در آینده.
