# KadriproReleases — مستودع إصدارات تطبيقات قادري

مستودع عام لحزم تطبيقات الأستاذ محمد قادري المجرّبة على الجهاز،
حتى تثبّت وتحدّث من داخل التطبيقات نفسها. الكود يبقى في
مستودعاته الخاصة؛ هنا الحزم وملفات الكتالوج فقط.

## التطبيقات

| التطبيق | الإصدار | الحزمة |
|---|---|---|
| CinemaKadripro | 0.55.15 | [`packages/CinemaKadripro_0.55.15_all.ipk.b64`](packages/CinemaKadripro_0.55.15_all.ipk.b64) |
| MultiPortalKadripro | 2.9.8 | [`packages/MultiPortalKadripro_2.9.8_all.ipk.b64`](packages/MultiPortalKadripro_2.9.8_all.ipk.b64) |
| KadriKeyboard — لوحة مفاتيح قادري | 1.2.6 | [`packages/KadriKeyboard_1.2.6_all.ipk.b64`](packages/KadriKeyboard_1.2.6_all.ipk.b64) |
| Kadripro IPK Vault — خزنة قادري | 0.6.6 | [`packages/KadriproIPKVault_0.6.6_all.ipk.b64`](packages/KadriproIPKVault_0.6.6_all.ipk.b64) |
| M3UChecker (Android) | 1.3 | [`packages/M3UChecker_1.3.apk.b64`](packages/M3UChecker_1.3.apk.b64) |
| FTP Kadri — FTP قادري (Android) | 1.3.3 | [`packages/FTP-Kadri_1.3.3.apk.b64`](packages/FTP-Kadri_1.3.3.apk.b64) |
| keyboard_kadripro — لوحة مفاتيح قادري برو (Android) | 0.4.47 | [keyboard_kadripro-0.4.47.apk](https://github.com/kadri68/KadriproReleases/releases/download/keyboard_kadripro-0.4.47/keyboard_kadripro-0.4.47.apk) |
| Kadripro LiveTranslator — مترجم قادري المباشر | 0.2.5 | [`packages/KadriproLiveTranslator_0.2.5_all.ipk.b64`](packages/KadriproLiveTranslator_0.2.5_all.ipk.b64) |
| Kadripro Universal Studio — استوديو قادري الشامل (Android) | 2.1 | [`packages/Kadripro-Universal-Studio_2.1.apk.b64`](packages/Kadripro-Universal-Studio_2.1.apk.b64) |
| FTP Kadri Astra — FTP قادري أسترا (Android) | 0.1.0-astra | [`packages/FTP-Kadri-Astra_0.1.0-astra.apk.b64`](packages/FTP-Kadri-Astra_0.1.0-astra.apk.b64) |
| FTP Kadri Astra — FTP قادري أسترا (Windows) | 0.1.0 | [FTP-Kadri-Astra-Windows.exe](https://github.com/kadri68/KadriproReleases/releases/download/ftp-kadri-astra-windows-0.1.0/FTP-Kadri-Astra-Windows.exe) |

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
