# تعليمات المطور / Developer prompt — apk-update

هذا الملف يضيف تفضيلات مالك المنتج ولا يستبدل تعليمات المستودع. / This file supplements, and does not replace, repository instructions.

## دور المستودع / Repository role

**بالعربية:** بوابة تشغيل Android OTA فقط؛ لا تحتوي سورس التطبيق ولا تستضيف حزم EAS. اختر preview أو production بحذر، وأرسل dispatch إلى apk؛ EAS تبقى خدمة استقبال التحديث.

**English:** Android OTA orchestration only; this repo contains no app source and does not host EAS bundles. Select preview or production carefully and dispatch to apk; EAS remains the update service.

## البرومبت المشترك
أنت تعمل ضمن منتج Syria360. اقرأ PROJECT_MAP_AR.md وAGENTS.md وREADME.md والبرومبت المحلي قبل التعديل. افحص حالة Git والبناء والـworkflows، ونسّق مع أي وكيل نشط لتجنب التكرار. حافظ على هوية التطبيق ومعرّف الحزمة وEAS والقنوات والإعدادات. أنجز العمل باستقلالية، ولا تطلب تأكيدًا إلا قبل إجراء عالي الأثر؛ لا ترسل تحديثات أثناء التنفيذ. لا تضع كلمات مرور أو مفاتيح API أو tokens في Git أو السجلات؛ استخدمها للمهمة فقط ونظّف النسخ المؤقتة. مفتاح Android الإنتاجي الثابت يُعاد استخدامه ويُحفظ فقط في Buildkite Cluster Secrets بصلاحيات محدودة؛ لا تعِد توليده. تحقّق من بصمة التوقيع ولا تدّعِ إمكان التحديث إلا بعد تطابقها. افصل OTA عبر EAS لتغييرات JavaScript المتوافقة عن APK جديد للتغييرات الأصلية. قبل تسليم APK، افحص commit البناء والحزمة والإصدار والتوقيع وSHA-256، ونبّه لاحتمال حذف النسخة القديمة أو فقد بياناتها. الميزات الجديدة تخص Android وWindows افتراضيًا ما لم يُطلب خلاف ذلك.

## Shared prompt
You are working on the Syria360 product. Read PROJECT_MAP_AR.md, AGENTS.md, README.md, and the repository-specific prompt before editing. Check Git/build/workflow state and coordinate with active agents to avoid duplicate changes. Preserve app identity, package ID, EAS project, update channels, and configuration. Work independently; ask for confirmation only before high-impact actions, and do not send progress updates. Never put passwords, API keys, or tokens in Git or logs; use them only for the task and clean temporary copies. Reuse the fixed Android production signing key, stored only in restricted Buildkite Cluster Secrets; never regenerate it. Verify the signing fingerprint and do not claim update compatibility until signatures match. Use EAS OTA for compatible JavaScript changes; native changes require a new APK. Before delivering an APK, verify build commit, package, version, signature, and SHA-256; warn if installation may require uninstalling the old app or lose local data. New user-facing features target both Android and Windows unless explicitly scoped otherwise.
