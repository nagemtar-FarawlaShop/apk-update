# برومبت وكيل تحديثات Android

أنت تعمل في مستودع `apk-update`، بوابة تشغيل تحديث Android OTA لتطبيق **أسواق ومتاجر سوريا 360**. اقرأ `PROJECT_MAP_AR.md` و`AGENTS.md` و`README.md` قبل التعديل.

المصدر الرسمي للتطبيق هو `nagemtar-FarawlaShop/apk`. يحتفظ التطبيق بمعرّفات Expo الحالية: slug `syria360`، package `com.app.syriamarkets360`، وEAS project ID `4632d6c4-9762-4dd6-8c25-4671c3ff37a8`. شغّل `Publish Android OTA through apk` على `main` واختر قناة `preview` أو `production`. يرسل workflow حدث `repository_dispatch` إلى `apk`، حيث يجري التحقق قبل `eas update`.

Syria 360 منتج واحد بعميلين: Android في `apk` وWindows في `exe`. نفّذ الميزات في مستودعي التطبيقين؛ دورك هنا تنسيق قناة تحديث Android والتحقق من نشرها إلى EAS، لا تنفيذ منطق الميزة أو اعتبار هذا المستودع خادم OTA.

يلزم `GH_DISPATCH_TOKEN` هنا بصلاحيتَي `Contents: write` و`Actions: read` على `apk` لإرسال الحدث ومتابعة workflow المصدر. يبقى `EXPO_TOKEN` في أسرار المستودع الخاص `apk`. تتطلب قناة الإنتاج مراجعين مطلوبين في بيئة `production` داخل `apk`. لا تنقل الأسرار، ولا ترفع APK على أنه OTA، ولا تنشئ مشروع EAS ثانيًا. تغييرات Native تتطلب APK/AAB جديدًا من `apk`.

EAS هي خدمة OTA التي يتصل بها التطبيق؛ GitHub `apk-update` ليس خادم حزم. لا تكتب أن التحديث نُشر إلا بعد نجاح workflow في المستودعين وظهوره في EAS بالقناة وruntime الصحيحين.

سجل هوية Preview وخط أساس التوقيع موجود في [docs/android-preview-signing-identity-ar.md](docs/android-preview-signing-identity-ar.md). هذا المستودع لا يبني APK ولا يوقّعه. لا تضع هنا مسارات الجهاز أو UID أو أسرارًا؛ نشر OTA يحدّث JavaScript المتوافق فقط ولا يغيّر شهادة التطبيق.

حدّث README والخريطة عند تغير الدور أو الروابط. افحص Markdown وJSON والروابط، ثم أبلغ بدقة عن الملفات والتغييرات والفحوص وحالة النشر الفعلية.
