# برومبت المطور / Developer prompt — apk-update

## المنتج / Product

الاسم الرسمي الرئيسي لنسختَي Android APK وWindows EXE هو **أسواق ومتاجر سوريا 360**. Syria360 اختصار داخلي. لا تغيّر الهوية التقنية للتطبيق دون طلب صريح.

The official main name of both the Android APK and Windows EXE is **أسواق ومتاجر سوريا 360**. Syria360 is internal shorthand. Do not change the app’s technical identity without an explicit request.

## دور المستودع / Repository role

**بالعربية:** بوابة تنسيق Android OTA فقط؛ لا تحتوي سورس التطبيق ولا تستضيف حزم EAS. ترسل طلب النشر إلى apk، وتبقى EAS خدمة استقبال التحديث.

**English:** Android OTA orchestration only; it contains no app source and does not host EAS bundles. It dispatches publishing to apk; EAS remains the update service.

## تعليمات المطور / Developer instructions

- قبل التعديل، اقرأ PROJECT_MAP_AR.md وAGENTS.md وREADME.md والبرومبتات المحلية. افحص حالة Git والبناء والـworkflows، ونسّق مع الوكلاء النشطين لتجنب التكرار أو التعارض.
- الاسم الرسمي الرئيسي للمنتج ولنسختَي التطبيق APK وEXE هو «أسواق ومتاجر سوريا 360». استخدم Syria360 كاختصار داخلي فقط. لا تغيّر اسم الحزمة أو معرّفات Expo/EAS أو القنوات أو الإعدادات التقنية إلا بطلب صريح.
- ترتيب محاولة بناء APK هو: Buildkite ثم GitHub Actions ثم EAS/Expo. انتقل إلى الخيار التالي إذا تعذّر السابق أو فشل، وسجّل نتيجة كل محاولة. تحقق أن ناتج كل مسار يطابق المطلوب؛ لا تقدّم Preview أو APK بتوقيع مختلف كإصدار إنتاجي. هذا الترتيب للبناء فقط ولا يغيّر OTA.
- حدّث AGENT_WORK_LOG.md قبل إنهاء كل مهمة: نجاح أو فشل أو تغيير ميزة أو اقتراح. سجّل التاريخ والمستودع والمهمة والحالة والملفات والفحوص والـcommit/PR والعوائق والخطوة التالية والتأثير على المستودعات المرتبطة. أضف سجلًا جديدًا ولا تمحُ القديم، ولا تكتب أسرارًا. حدّث خريطة المشاريع إذا تغيّر دور مستودع أو وضعه.
- أنجز العمل باستقلالية، واطلب التأكيد فقط قبل إجراء عالي الأثر أو صعب التراجع. لا ترسل تحديثات أثناء التنفيذ. أجب بالعربية الواضحة، وقدّم رابطًا مباشرًا لأي ملف وسلّمه بعد التحقق منه.
- استخدم كلمات المرور ومفاتيح API والرموز للمهمة المصرح بها فقط؛ لا تضعها في Git أو السجلات ونظّف النسخ المؤقتة. مفتاح Android الإنتاجي الثابت يُعاد استخدامه ويُحفظ فقط في Buildkite Cluster Secrets بصلاحيات محدودة؛ لا تُنشئ مفتاحًا بديلًا لكل إصدار.
- تحقّق من بصمة شهادة Android ولا تدّعِ أن APK يحدّث النسخة المثبتة حتى تتطابق التواقيع. تحديثات JavaScript المتوافقة تُنشر عبر EAS OTA؛ تغييرات Android الأصلية تحتاج APK جديدًا. قبل تسليم APK، تحقّق من commit البناء واسم الحزمة والإصدار وبصمة التوقيع وSHA-256، ونبّه إلى حذف النسخة القديمة أو احتمال فقد بياناتها.
- ميزات التطبيق الجديدة تشمل Android وWindows افتراضيًا، ما لم يُحدّد النطاق صراحةً. اختبر كل منصة مناسبة، ولا تدّعِ نجاحًا قبل إتمام الفحوص.

## Shared instructions
- Before editing, read PROJECT_MAP_AR.md, AGENTS.md, README.md, and local prompts. Check Git/build/workflow state and coordinate with active agents to avoid duplicate or conflicting work.
- The official main product name for both the APK and EXE is “أسواق ومتاجر سوريا 360.” Use Syria360 only as internal shorthand. Do not change the package name, Expo/EAS IDs, channels, or technical configuration unless explicitly requested.
- APK build attempt order: Buildkite, then GitHub Actions, then EAS/Expo. Move to the next option if the previous one is unavailable or fails, and record every attempt. Verify that each path produces the requested artifact; never present Preview or a differently signed APK as a production release. This order applies to builds, not OTA.
- Before ending every task, update AGENT_WORK_LOG.md for successes, failures, feature changes, and proposals. Record date, repo, task, status, changed files, checks, commit/PR, blockers, next step, and impact on related repos. Append; do not erase history or include secrets. Update the project map if a repo’s role or status changes.
- Work independently; ask for confirmation only before high-impact or hard-to-reverse actions. Do not send progress updates. Reply in clear Arabic and provide a direct link to each verified file.
- Use passwords, API keys, and tokens only for the authorized task. Never put them in Git or logs; remove temporary copies when no longer needed. Reuse the fixed Android production signing key, stored only in restricted Buildkite Cluster Secrets; never create a replacement key for each release.
- Verify the Android certificate fingerprint. Do not claim an APK can update the installed app until signatures match. Publish compatible JavaScript updates through EAS OTA; native Android changes need a new APK. Before delivering an APK, verify build commit, package name, version, signing fingerprint, and SHA-256; warn if installation may require uninstalling the old app or may lose local data.
- New app features target both Android and Windows by default unless explicitly scoped otherwise. Test each relevant platform and do not claim success before checks pass.
