# تعليمات العمل في apk-update

هذا المستودع لتوثيق وتنسيق تحديثات Android OTA. اقرأ [PROJECT_MAP_AR.md](PROJECT_MAP_AR.md) و[README.md](README.md) قبل أي تعديل.

- سورس Android الرسمي في `apk`. معرّفات Expo/EAS محفوظة هناك؛ لا تنشئ مشروع EAS جديدًا ولا تغيّر slug أو package أو project ID.
- ناقل OTA الحالي هو Expo EAS. النشر ينفذه workflow الموجود في `apk` ويتطلب `EXPO_TOKEN`. لا توحِ بأن GitHub Releases أو هذا المستودع يرسلان Expo OTA بذاتهما.
- حدّث سجلات التغيير والبيانات فقط بعد التحقق من إصدار EAS والقناة وruntime. لا ترفع أسرارًا أو ملفات APK شخصية.
- ميّز بين تحديث JavaScript عبر OTA وبين بناء APK/AAB اللازم لتغييرات Native.
- اختبر صحة Markdown وJSON والروابط قبل commit. لا تذكر تحديثًا منشورًا قبل نجاح قناة EAS.
