# مركبات — 3bot Vehicles

تطبيق أندرويد مستقل مبني باستخدام Trusted Web Activity. يفتح [التطبيق الأصلي](https://3bot.dev/markabati/) ولا يستبدل بيانات المستخدم أو يغيّر الشفرة العامة.

- الحزمة: `dev.threebot.vehicles`
- الإصدار: `1.0.0` (versionCode 1)
- النطاق: `https://3bot.dev/markabati/`
- التوقيع: مفتاح مستقل محفوظ في GitHub Actions Secrets (`ANDROID_KEYSTORE_BASE64` و`ANDROID_KEY_PASSWORD`). الشهادة العامة فقط ضمن المستودع.
- إصدار رسمي عبر Actions / android-twa / Run workflow / publish_release؛ لا تُنشر حزم Debug.
- التثبيت على جهاز Android 7+، ويحتاج تشغيلًا فعليًا لاختبار الأذونات والعمل دون اتصال. للأمان لا يُنقل التخزين المحلي تلقائيًا بين التطبيقات أو المتصفحات.

شفرة الويب: https://github.com/lla8ll/3bot
