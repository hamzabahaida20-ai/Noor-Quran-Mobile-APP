# نور القرآن — مشروع Android (Capacitor 8)

الإصدارات: Capacitor 8 | Node 22+ | JDK 21 | Gradle 8.14.3 | AGP 8.13.0 | minSdk 24 | compile/target SDK 36

## البناء عبر GitHub Actions
1. أنشئ مستودعاً جديداً وارفع محتويات هذا المجلد كما هي (بما فيها المجلد المخفي `.github`).
2. تبويب Actions ← Build Android APK ← Run workflow (أو يعمل تلقائياً عند أي push).
3. بعد النجاح نزّل `noor-quran-debug-apk` من قسم Artifacts، وفيه `app-debug.apk`.

## البناء محلياً
```
npm install
npx cap sync android
cd android
gradle wrapper --gradle-version 8.14.3 --distribution-type all   # مرة واحدة لتوليد gradle-wrapper.jar
./gradlew assembleDebug        # على ويندوز: gradlew.bat assembleDebug
```
الناتج: `android/app/build/outputs/apk/debug/app-debug.apk`

## تعديل الواجهة
عدّل `www/index.html` ثم نفّذ `npx cap sync android` (الـ workflow ينفذها تلقائياً).
