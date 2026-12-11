# تعليمات العمل في apk-update

هذا المستودع بوابة تشغيل تحديثات Android OTA. اقرأ [PROJECT_MAP_AR.md](PROJECT_MAP_AR.md) و[README.md](README.md) قبل أي تعديل.

- سورس Android الرسمي في `apk`. معرّفات Expo/EAS محفوظة هناك؛ لا تنشئ مشروع EAS جديدًا ولا تغيّر slug أو package أو project ID.
- المنتج له عميل Windows في `exe` أيضًا. ميزات التطبيق تُنفذ وتُختبر في `apk` و`exe`؛ هذا المستودع لا يحتوي كود ميزات التطبيق.
- شغّل workflow `Publish Android OTA through apk` يدويًا من `main` واختر `preview` أو `production`. يرسل `repository_dispatch` إلى `apk`؛ workflow المصدر لا يعمل عند push إلى `main`.
- يلزم `GH_DISPATCH_TOKEN` هنا بصلاحيتَي `Contents: write` و`Actions: read` على مستودع `apk` لإرسال الحدث ومتابعة workflow المصدر. يبقى `EXPO_TOKEN` في أسرار Actions في المستودع الخاص `apk`، ولا تنقل السر إلى هذا المستودع العام.
- اضبط مراجعين مطلوبين في بيئة GitHub `production` في `apk` قبل نشر الإنتاج. اسم البيئة وحده لا ينشئ قاعدة موافقة.
- EAS هي خدمة الاستقبال داخل التطبيق. لا توحِ بأن هذا المستودع يستضيف حزم Expo أو أن تعديل ملف فيه ينشر تحديثًا.
- لا تكتب أن تحديثًا نُشر إلا بعد نجاح الإجراءين والتحقق من القناة وruntime في EAS. لا ترفع APK يدويًا على أنه OTA.
- ميّز بين تحديث JavaScript عبر OTA وبين بناء APK/AAB اللازم لتغييرات Native.
- هذا المستودع لا يوقّع APK. هوية Preview المثبتة وسجل البصمات موثقان في [docs/android-preview-signing-identity-ar.md](docs/android-preview-signing-identity-ar.md). نشر OTA لا يغيّر شهادة APK؛ لإصدار APK تحديثي يجب استخدام المفتاح الثابت المطابق في مستودع `apk` والتحقق من package والتوقيع و`versionCode`.
- اختبر صحة Markdown وJSON والروابط قبل commit. لا تذكر تحديثًا منشورًا قبل نجاح قناة EAS.
