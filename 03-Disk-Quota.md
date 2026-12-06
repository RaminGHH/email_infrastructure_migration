# 03 – تنظیم و بررسی Disk Quota

**وضعیت:** Accounting و Enforcement تأیید شده؛ تست quota کاربر واقعی انجام نشده است.  
**تاریخ:** 2026-12-01

## 1. هدف و پیش‌نیاز

محدودیت مصرف دیسک برای کاربران DirectAdmin و امکان Project Quota روی XFS. ابتدا [مرحله دیسک](02-Storage-and-Partitioning.md) را کامل کن. Quota سیستم‌فایل با quota صندوق ایمیل (Maildir/Dovecot) یکسان نیست؛ هر دو باید بعداً تست شوند.

## 2. بررسی و تنظیم (Read-only سپس Modify)

```bash
findmnt /home
xfs_quota -x -c 'state' /home
da config-get quota_partition
```

دستورها mount option، وضعیت حسابداری/اعمال محدودیت و مسیر quota در DirectAdmin را نشان می‌دهند.

در پروژه جدید، اگر XFS بدون quota فعال است، پس از بکاپ fstab و برنامه توقف سرویس‌ها، گزینه‌های mount را به `defaults,uquota,pquota` تغییر بده؛ اعتبار fstab را کنترل و mount مجدد/reboot برنامه‌ریزی‌شده انجام بده. فعال‌کردن quota روی XFS صرفاً با تغییر config DA انجام نمی‌شود. برای `/` از تنظیمات همان پروژه پیروی کن.

اگر مسیر DA نادرست است، نمونه روش تغییر (فقط روی نصب معتبر و پس از بکاپ):

```bash
cp -a /usr/local/directadmin/conf/directadmin.conf /root/directadmin.conf.before-quota
da config-set quota_partition /home --no-reload
systemctl restart directadmin
da config-get quota_partition
```

این نمونه تغییر تنظیمات و restart دارد؛ در پروژه فعلی مقدار `/home` قبلاً تأیید شده و اجرای مجدد لازم نیست. با توجه به سابقه لایسنس، restart بی‌دلیل انجام نشود.

## 3. خروجی واقعی

```text
User quota state on /home (/dev/sdb1)
  Accounting: ON
  Enforcement: ON
Group quota state on /home (/dev/sdb1)
  Accounting: OFF
  Enforcement: OFF
Project quota state on /home (/dev/sdb1)
  Accounting: ON
  Enforcement: ON
```

Grace time برای blocks و inodes در User و Project برابر 7 روز؛ Group Quota خاموش است و مطابق طراحی فعلی است. `quota_partition=/home` در بررسی قبلی ثبت شد.

## 4. بررسی تکمیلی (پیشنهادی؛ هنوز اجرا نشده)

```bash
xfs_quota -x -c 'report -h -u' /home
xfs_quota -x -c 'report -h -p' /home
```

گزارش محدودیت‌ها و مصرف، بدون تغییر. پس از ساخت `mailtest`، حد واقعی پکیج و quota صندوق‌ها را با پیام‌های آزمایشی کوچک و کنترل‌شده بررسی کن؛ دیسک را عمداً پر نکن. Accounting ON به‌تنهایی به معنای اختصاص حد صحیح به همه کاربران نیست.

## 5. بازگشت و Gate

در صورت اشکال، تنظیم قبلی DA و mount را از بکاپ دقیق و با توقف سرویس‌ها بازگردان. غیرفعال‌کردن quota ممکن است محدودیت مصرف را بردارد؛ روی سرور عملیاتی بدون برنامه انجام نشود.

- [x] User Accounting و Enforcement.
- [x] Project Accounting و Enforcement.
- [x] DA quota_partition روی /home.
- [ ] تست عملی limit حساب آزمایشی و quota صندوق ایمیل.
