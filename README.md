# KadriproReleases — مستودع إصدارات تطبيقات قادري

مستودع عام لحزم تطبيقات الأستاذ محمد قادري المجرّبة على الجهاز،
حتى تثبّت وتحدّث من داخل التطبيقات نفسها. الكود يبقى في
مستودعاته الخاصة؛ هنا الحزم وملفات الكتالوج فقط.

## التطبيقات

| التطبيق | الإصدار | الحزمة |
|---|---|---|
| CinemaKadripro | 0.55.0 | `packages/CinemaKadripro_0.55.0_all.ipk.b64` |
| MultiPortalKadripro | 2.9.4 | `packages/MultiPortalKadripro_2.9.4_all.ipk.b64` |
| KadriKeyboard — لوحة مفاتيح قادري | 1.2.5 | `packages/KadriKeyboard_1.2.5_all.ipk.b64` |
| Kadripro IPK Vault — خزنة قادري | 0.5.1 | `packages/KadriproIPKVault_0.5.1_all.ipk.b64` |
| M3UChecker (Android) | 1.2 | `packages/M3UChecker_1.2.apk.b64` |

## ملفات الكتالوج

- `catalog.json`: كتالوج التطبيقات كلها (إصدار، رابط حزمة،
  بصمة SHA256، ملاحظات) — تقرأه التطبيقات لفحص التحديث
  و«مركز تطبيقات قادري» داخل CinemaKadripro.
- `update.json`: ملف تحديث CinemaKadripro.
- `links.json`: روابط الباقات الرسمية المحدّثة لـCinemaKadripro.

## لماذا `.b64`؟

الحزم مرمّزة base64 لأن أداة النشر المتاحة نصية فقط.
التطبيقات تنزّلها وتفكّها وتتحقق من بصمة SHA256 المعلنة في
الكتالوج قبل أي تثبيت، ولا تحديث صامت أبداً: التأكيد للمستعمل.
للتثبيت اليدوي: فكّ الترميز (`base64 -d`) ثم ثبّت IPK كالمعتاد.

© Mohamed Kadri — جميع الحقوق محفوظة.
