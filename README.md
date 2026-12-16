# مختبر الصغار (Little Lab)

تطبيق ألعاب تعليمية تفاعلية للأطفال من 3 إلى 10 سنوات، بواجهة عربية كاملة واتجاه RTL.

## محتويات المشروع
- `www/index.html`: واجهة التطبيق والألعاب التفاعلية.
- `package.json`: إعدادات مشروع Capacitor.
- `capacitor.config.json`: إعدادات تطبيق Android (الحزمة `com.oshi.littlelab`).
- `.github/workflows/build-apk.yml`: بناء APK تجريبي عبر GitHub Actions.

## البناء
عند رفع المشروع إلى GitHub، افتح تبويب Actions وشغّل سير عمل **Build Android APK** أو ادفع تحديثاً إلى فرع main. بعد نجاح البناء ستجد ملف APK ضمن Artifacts.

ملاحظة: هذا سير بناء Debug للتجربة، وليس إصداراً موقّعاً للنشر العام.
