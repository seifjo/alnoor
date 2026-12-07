# النور · AlNoor

تطبيق إسلامي شامل مبني بـ **Flutter**: مواقيت الصلاة والقبلة، القرآن الكريم بالصوت لكل سورة، الأذكار والسبحة، مساعد حفظ القرآن، السيرة والأنبياء والأحاديث، ورحلات تعافٍ روحية. عربي أولًا، بواجهة RTL وثيم داكن.

> **English:** AlNoor is a full Islamic app built with Flutter: prayer times and qibla, the Quran with per-surah audio, adhkar and tasbeeh, a hifz (memorization) assistant with recitation recording, seerah, prophets, hadith, asma ul-husna, nasheed, an Islamic quiz, and Quran race rooms. Arabic-first, RTL, dark theme, offline content.

**تحميل التطبيق:** [AlNoor v1.0.0 APK](https://github.com/seifjo/alnoor/releases/tag/v1.0.0) · **آخر إصدار للكود:** 1.0.1+5

## لقطات من التطبيق

| قائمة السور | قراءة سورة | مواقيت الصلاة |
|---|---|---|
| ![قائمة السور](https://protoflio-khaki.vercel.app/uploads/images/1788301548809-ozklyd.webp) | ![قراءة سورة](https://protoflio-khaki.vercel.app/uploads/images/1788301549584-ix3j7v.webp) | ![مواقيت الصلاة](https://protoflio-khaki.vercel.app/uploads/images/1788301550109-tvx8yn.webp) |

| القبلة | الأذكار | تقدم الختمة | رحلات التعافي |
|---|---|---|---|
| ![القبلة](https://protoflio-khaki.vercel.app/uploads/images/1788301549059-nowydd.webp) | ![الأذكار](https://protoflio-khaki.vercel.app/uploads/images/1788301549318-4h7d1i.webp) | ![الختمة](https://protoflio-khaki.vercel.app/uploads/images/1788301550392-3dnmll.webp) | ![رحلات التعافي](https://protoflio-khaki.vercel.app/uploads/images/1788302843555-drop5w.webp) |

## المميزات

### الصلاة
- **مواقيت الصلاة** محسوبة على الجهاز (حزمة `adhan`) حسب الموقع، مع إشعارات الأذان وتوقيتات الصلوات الخمس.
- **القبلة** ببوصلة الجهاز (`flutter_compass` + `sensors_plus`).
- **تقويم هجري** مدمج.

### القرآن الكريم
- **مصحف كامل** بالنص العثماني (`assets/quran/uthmani.json`).
- **صوت لكل سورة** مع مشغل موحّد يعمل في الخلفية وعلى شاشة القفل (`just_audio` + `audio_service`).
- **شرح السور**: مقدمات وأقسام لكل سورة.
- **تفسير** مضمّن سورة بسورة وآية بآية.
- **الختمة**: متابعة الورد والتقدم في المصحف.
- **المحفوظات**: حفظ الآيات والسور في مكتبتك.

### الأذكار والدعاء
- **أذكار يومية** مصنّفة، لكل ذكر عدّاد خاص.
- **مكتبة أدعية** مصنّفة.
- **سبحة رقمية** بعدّاد وحفظ للتسبيح.

### العلم والسيرة
- **السيرة النبوية** بفصول ومراحل.
- **قصص الأنبياء** بفصول لكل نبي.
- **مكتبة أحاديث** مع شروح.
- **أسماء الله الحسنى**.
- **بحث معرفي** داخل المحتوى، و**اختبار إسلامي** (quiz) ببنك أسئلة.

### الحفظ
- **مساعد حفظ القرآن (hifz)**: خطة حفظ تكيفية، تكرار ومراجعة، تسجيل تلاوتك ومقارنة النص، إحصائيات وتذكيرات.

### المجتمع والالتزام
- **غرف سباق القرآن**: غرف قراءة تنافسية بمزامنة لحظية عبر Firebase Realtime Database.
- **رحلات التعافي**: رحلات روحية للتعافي من العادات، مع مراحل ومحتوى.
- **تتبع العبادات**، **أهداف يومية**، **إنجازات** و**مكافآت** و**إحصائيات**.

### أخرى
- **مكتبة أناشيد** بملفات صوتية مرفقة.
- **وضع داكن** وواجهة عربية RTL بالكامل.
- التطبيق يعمل **بدون إنترنت** للمحتوى المحلي.

## التقنيات

| الطبقة | المستخدم |
|---|---|
| الإطار | Flutter (Dart SDK ^3.10.7) |
| إدارة الحالة | `provider` |
| التخزين المحلي | `hive` + `hive_flutter` + `shared_preferences` |
| الصوت | `just_audio`, `audio_service`, `audio_session` |
| التسجيل | `record` |
| الموقع والقبلة | `geolocator`, `geocoding`, `flutter_compass`, `sensors_plus` |
| الإشعارات | `flutter_local_notifications`, `timezone`, `flutter_timezone` |
| المزامنة اللحظية | `firebase_core`, `firebase_auth`, `firebase_database` |
| واجهة | `google_fonts`, `flutter_svg`, Material 3 |
| الترجمة والتنسيق | `intl`, `flutter_localizations`, `hijri` |

## بنية المشروع

```
lib/
├── core/            # التنقل، الثيم، الخدمات، أدوات مساعدة
├── data/            # مصادر البيانات
├── features/hifz/   # مساعد الحفظ: خطة تكيفية، تسجيل، ASR، إحصائيات
├── models/          # نماذج البيانات
├── providers/       # إدارة الحالة
├── screens/         # 30 شاشة: quran, prayer_times, qibla, adhkar, seerah,
│                    # prophets, hadith, asma, nasheed, quiz, quran_race, journeys ...
├── l10n/            # الترجمة
└── widgets/         # مكونات مشتركة
assets/
├── quran/           # النص العثماني
├── knowledge/       # شرح السور، التفسير، السيرة، الأنبياء
├── hadith/          # مكتبة الأحاديث والشروح
├── quiz/            # بنك الأسئلة
├── Anashed/         # الأناشيد
└── images/          # أيقونات ورسومات
docs/                # تقارير التنفيذ، تغطية المحتوى، مواصفات مساعد الحفظ
```

## المحتوى والمصادر

- محتوى القرآن والتفسير والسيرة والأحاديث يُشحن كملفات JSON داخل `assets/knowledge` و`assets/hadith`، مع تقارير تغطية ومصادر في `docs/` و`docs/content_production/`.
- رسومات شاشة "المزيد" من إنتاج خاص للمشروع (AI-generated)، وليست صورًا فوتوغرافية منسوبة لمواقع تاريخية. التفاصيل في `assets/images/more/LICENSES.md`.

## التشغيل

```bash
flutter pub get
flutter run                 # تشغيل على جهاز/محاكي متصل
flutter build apk --release # بناء ملف APK
```

غرف سباق القرآن تعمل عبر Firebase Realtime Database، وإعداد Firebase مضمّن داخل مشروع Android.

## الإصدارات

- **v1.0.0**: أول إصدار عام مع APK. [صفحة الإصدار](https://github.com/seifjo/alnoor/releases/tag/v1.0.0) · [تحميل مباشر](https://github.com/seifjo/alnoor/releases/download/v1.0.0/AlNoor-v1.0.0.apk)

## روابط

- الكود المصدري: https://github.com/seifjo/alnoor
- صفحة المشروع على بورتفوليو سيف كامل: https://protoflio-khaki.vercel.app/projects/alnoor
