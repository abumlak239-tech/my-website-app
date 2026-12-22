# طريقة تحويل هذا المشروع إلى ملف APK حقيقي

## الطريقة الأولى: عبر GitHub Actions (مجاناً وبدون كمبيوتر)
1. أنشئ مستودعاً (Repository) جديداً على GitHub.
2. فك ضغط هذا الملف وارفع جميع الملفات (بما فيها مجلد `.github`) إلى المستودع.
3. افتح تبويب **Actions** ثم اختر **Build Signed APK** وشغّل البناء (**Run workflow**).
4. بعد دقيقتين تقريباً، ستجد ملف **app-release-apk** جاهزاً للتحميل أسفل صفحة البناء.

## الطريقة الثانية: عبر Android Studio
1. افتح هذا المجلد داخل برنامج Android Studio.
2. انتظر اكتمال مزامنة Gradle.
3. من القائمة العلوية اختر: **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

---
- اسم التطبيق: Whatbot
- معرّف الحزمة: studio.ai.app
- رابط الموقع: https://accounts.google.com/v3/signin/identifier?continue=https://aistudio.google.com/apps/f285004a-d793-4f42-b7e0-926ec8340e87?fullscreenApplet%3Dtrue&followup=https://aistudio.google.com/apps/f285004a-d793-4f42-b7e0-926ec8340e87?fullscreenApplet%3Dtrue&ltmpl=aistudio&passive=1209600&flowName=GlifWebSignIn&flowEntry=ServiceLogin&dsh=S1496743505:1797954867301589
- إصدار أندرويد: minSdk 24 / targetSdk 35
