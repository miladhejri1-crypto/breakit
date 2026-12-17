# راهنمای انتشار «بشکن»

## ۱) قبل از هر چیز
- `appId` در `capacitor.config.json` رو به یه شناسه‌ی یکتا و مال خودت تغییر بده (مثلاً `ir.yourname.breakit`). بعد از انتشار دیگه عوض نمی‌شه.
- توی `privacy-policy.html` ایمیلت رو بذار و صفحه رو با GitHub Pages منتشر کن (لینکش رو مارکت‌ها می‌خوان).

## ۲) ساخت کلید امضا (یک بار، و حتماً نگهش دار)
    keytool -genkeypair -v -keystore release.keystore -alias breakit -keyalg RSA -keysize 2048 -validity 10000
    base64 -w0 release.keystore      # (روی مک: base64 -i release.keystore)
فایل `release.keystore` رو **توی ریپو نذار**؛ اگه گمش کنی دیگه نمی‌تونی آپدیت بدی.

## ۳) Secretها (Settings ← Secrets and variables ← Actions)
`KEYSTORE_BASE64` ، `KEY_ALIAS` ، `STORE_PASSWORD` ، `KEY_PASSWORD`

## ۴) ساخت
Actions ← **Build Release** ← Run workflow. خروجی: `app-release.apk` (برای بازار و مایکت) و `app-release.aab` (برای Google Play).

## متن معرفی (برای مارکت)
**عنوان:** بشکن – بازی شکستن وسایل
**توضیح کوتاه:** با سوزن، چکش، چوب و بمب هر چی دیدی بشکن!
**توضیح کامل:** ۱۵۰ مرحله شکستن‌های رنگارنگ! تخم‌مرغ، لیوان، آینه، تلویزیون، ماشین و حتی کره‌ی زمین. صدای شکستن واقعی‌نما، لرزش، ترکش‌های رنگی، ضریب امتیاز پشت‌سرهم و مرحله‌های غول هر ۱۰ مرحله. بدون تبلیغ و بدون نیاز به اینترنت.
**دسته‌بندی:** بازی ← آرکید/سرگرمی  •  **رده‌ی سنی:** همه  •  **قیمت:** رایگان

## تصاویر موردنیاز مارکت
آیکون ۵۱۲×۵۱۲ (از `assets/icon.png` کوچیکش کن)، چند اسکرین‌شات از گوشی، و برای Google Play یه تصویر شاخص ۱۰۲۴×۵۰۰.
