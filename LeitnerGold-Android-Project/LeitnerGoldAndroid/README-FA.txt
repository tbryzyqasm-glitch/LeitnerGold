پروژه اندروید جعبه لایتنر طلایی

- فایل HTML اصلی بدون ویرایش در app/src/main/assets/index.html قرار دارد.
- تصویر ارسالی شما به عنوان آیکون برنامه استفاده شده است.
- برای ساخت APK در Android Studio:
  1) پوشه LeitnerGold را باز کنید.
  2) منتظر بمانید Gradle Sync تمام شود.
  3) از منوی Build گزینه Build Bundle(s) / APK(s) و سپس Build APK(s) را بزنید.
  4) فایل خروجی در app/build/outputs/apk/debug/app-debug.apk خواهد بود.

ساخت با GitHub Actions:
- کل محتویات این پوشه را در یک مخزن GitHub بارگذاری کنید.
- از زبانه Actions، گردش کار Build Android APK را اجرا کنید.
- فایل APK در بخش Artifacts همان اجرای workflow قرار می‌گیرد.

نکته: این محیط ابزار Android SDK/Gradle ندارد؛ بنابراین APK نهایی در اینجا کامپایل نشده و این فایل، پروژه آماده ساخت APK است.
