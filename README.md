# تحديثات Android OTA — Syria 360

هذا المستودع العام مخصص لتوثيق وتنسيق تحديثات OTA لتطبيق Android الرسمي. الخريطة الكاملة وأدوار المشاريع في [PROJECT_MAP_AR.md](PROJECT_MAP_AR.md).

سورس التطبيق موجود في المستودع الخاص [apk](https://github.com/nagemtar-FarawlaShop/apk). النشر الفعلي لتحديثات JavaScript يتم حاليًا عبر Expo EAS من GitHub Actions workflow `Publish Expo OTA Update` في `apk`. يحتاج workflow إلى secret باسم `EXPO_TOKEN`. وجود هذا المستودع أو تحديث ملف فيه لا يرسل OTA بذاته.

استخدم هذا المستودع لسجلات التحديثات وبياناتها وتعليمات التشغيل المتوافقة مع EAS. لا ترفع سورس التطبيق أو الأسرار. لا تستخدمه لتوزيع APK يدوي على أنه OTA، ولا تدّعِ نشر تحديث إلا بعد نجاح workflow والتحقق من تحديث EAS والقناة المقصودة.

تغييرات JavaScript والواجهة المتوافقة مع runtime يمكن أن تصل عبر OTA. تغييرات Native أو الصلاحيات أو مكتبات Native تحتاج إصدار APK/AAB جديدًا من `apk`، مع مطابقة package والتوقيع و`versionCode`.

## تعليمات الوكلاء

اقرأ [AGENTS.md](AGENTS.md)، [AI_AGENT_PROMPT_AR.md](AI_AGENT_PROMPT_AR.md)، و[PROJECT_MAP_AR.md](PROJECT_MAP_AR.md) قبل تعديل السجلات أو إعدادات التحديث.
