# هوية Android Preview وخط أساس التحديث

هذا سجل عام لهوية APK المعاينة التي تمثل خط الأساس للتوافق، مع توثيق build لاحق يحمل توقيعًا مختلفًا. مستودع `apk-update` لا يبني APK ولا يوقّعه؛ يحتفظ بهذا المرجع لتمييز OTA عن تحديث التطبيق الأصلي.

## خط الأساس: Buildkite #32

| الحقل | القيمة |
|---|---|
| Buildkite | [#32](https://buildkite.com/nagemtar-farawlashop/syria360-android/builds/32) |
| Commit | `a62d7543c16223ce8dd0e00a56e9e39173d268d0` |
| Package | `com.app.syriamarkets360.preview` |
| نشاط التشغيل | `com.app.syriamarkets360.preview.MainActivity` |
| الإصدار / versionCode | `1.0.26` / `32` |
| minSdk / targetSdk | `24 / 36` |
| شهادة التوقيع SHA-1 | `0B81F27063EFD59D10B85CC04735781E0FC070D1` |
| شهادة التوقيع SHA-256 | `66450BA06D6DA699D4CC54BA03034C56239EF83CC77D1BBB2C717B78AB8D0032` |
| APK SHA-256 | `389aca55eca1cae11bca8b0b420277c1ba81913b21ef17a0e04281fec088a1cb` |

## build غير متوافق: Buildkite #33

| الحقل | القيمة |
|---|---|
| Buildkite | [#33](https://buildkite.com/nagemtar-farawlashop/syria360-android/builds/33) — البناء ناجح |
| Commit | `895cbbacb2e8f436dce8efb47fa055593bced070` |
| Package / versionCode | `com.app.syriamarkets360.preview` / `33` |
| شهادة التوقيع SHA-1 | `1F39346D3B843C88774C8E3768AFEF942F5CAFD1` |
| شهادة التوقيع SHA-256 | `432FA6E3585EFCC5BF2CFFFC684D8251EB3BFA546F9C049429CBF13B9B34ED07` |
| APK SHA-256 | `2b8c8be44b72a5459a403c30e82a2ff56205fd2ad2f415e775efc26214add563` |

شهادة #33 مختلفة عن شهادة #32؛ لذلك لا يحدّث APK #33 النسخة المثبتة من #32 فوقها. يلزم تطابق اسم الحزمة والتوقيع وارتفاع `versionCode` معًا.

## فصل التوقيع عن OTA

تحديثات `apk-update` تنسق نشر JavaScript المتوافق إلى EAS، ولا تنشئ APK ولا تغير توقيعه. تغييرات Android الأصلية تتطلب APK جديدًا موقّعًا بالمفتاح الأصلي الثابت في مستودع `apk`. لا تضع في هذا المستودع العام مسارات الجهاز أو UID أو أسرار التوقيع.

تفاصيل أسماء الأسرار وقواعد استعادة مفتاح Preview محفوظة في تعليمات مستودع التطبيق الخاص `apk`، وليست جزءًا من بوابة OTA العامة.
