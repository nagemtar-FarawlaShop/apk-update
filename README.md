# تحديثات Android OTA — Syria 360

هذا المستودع العام هو بوابة تشغيل قناة تحديث Android OTA. الخريطة الكاملة وأدوار المشاريع في [PROJECT_MAP_AR.md](PROJECT_MAP_AR.md).

سورس التطبيق موجود في المستودع الخاص [apk](https://github.com/nagemtar-FarawlaShop/apk). شغّل من **Actions** إجراء `Publish Android OTA through apk` على `main` واختر `preview` أو `production`. يرسل الإجراء `repository_dispatch` إلى workflow الخاص `Publish Expo OTA Update` في `apk`، حيث تُراجع هوية EAS والحزمة والقناة وruntime قبل النشر. Expo EAS هي خدمة الاستقبال التي يتصل بها التطبيق؛ هذا المستودع لا يستضيف حزم التحديث.

Syria 360 منتج واحد له عميل Android في `apk` وعميل Windows في `exe`. كل ميزة للمستخدم تشمل التطبيقين افتراضيًا؛ هذا المستودع يخص تنسيق ونشر تحديث Android فقط. التطبيق نفسه يتصل بخدمة Expo EAS، ولا يحمّل حزمة OTA مباشرة من GitHub `apk-update`.

إعداد التشغيل يتطلب Actions secret `GH_DISPATCH_TOKEN` هنا، محدودًا بمستودع `apk` وبصلاحيتي `Contents: write` لإرسال الحدث و`Actions: read` لمتابعة نتيجة النشر. يبقى `EXPO_TOKEN` في أسرار المستودع الخاص `apk`. أنشئ فيه بيئة `production` وحدد مراجعين مطلوبين قبل نشر الإنتاج. لا تضع أسرارًا هنا، ولا تعلن تحديثًا منشورًا قبل نجاح workflow وظهوره في EAS للقناة المقصودة.

بعد التشغيل، تحقق من نجاح إجراء البوابة هنا ومن نجاح `Publish Expo OTA Update` في `apk`، ومن أن القناة وruntime يطابقان APK المثبت. لا تستخدم هذا المستودع لتوزيع APK يدويًا على أنه OTA.

تغييرات JavaScript والواجهة المتوافقة مع runtime يمكن أن تصل عبر OTA. تغييرات Native أو الصلاحيات أو مكتبات Native تحتاج إصدار APK/AAB جديدًا من `apk`، مع مطابقة package والتوقيع و`versionCode`.

مرجع هوية Android Preview وخط أساس النسخة المثبتة وسجل builds هو [سجل هوية التوقيع](docs/android-preview-signing-identity-ar.md). هذا المستودع العام ينسخ بيانات الإصدار والبصمات العامة فقط؛ لا يحتوي مسارات جهاز أو UID أو أسرار توقيع. بوابة OTA لا تنشئ APK ولا تغيّر شهادته.

## تعليمات الوكلاء

اقرأ [AGENTS.md](AGENTS.md)، [AI_AGENT_PROMPT_AR.md](AI_AGENT_PROMPT_AR.md)، و[PROJECT_MAP_AR.md](PROJECT_MAP_AR.md) قبل تعديل السجلات أو إعدادات التحديث.
