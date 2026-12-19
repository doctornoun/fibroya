# فيبرويا — نسخة أندرويد (APK)

تطبيق أندرويد صغير بيفتح تطبيق فيبرويا جواه.

## التحميل

أحدث نسخة APK:
https://github.com/doctornoun/fibroya/releases/latest/download/fibroya.apk

## تغيير رابط التطبيق

في الملف `app/src/main/java/eg/doctornoun/fibroya/MainActivity.java` غير السطر:
`private static final String START_URL = "...";`

وأعمل commit، والـ GitHub Action هيبني نسخة جديدة لوحده.

## البناء يدويًا

```
gradle assembleDebug
```
