# የኡስታዝ አቡ ዘከሪያ ሙሐመድ አል-ወልቂጢይ 2 ኦፍላይን መተግበሪያዎች (Two Standalone Offline Apps)

This repository contains **two separate, standalone 100% offline React Native (Expo SDK 58) Android applications** for lessons taught by **Ustaz Abu Zekeriya Muhammed Al-Welqitiy** ([`@abuzekeryamuhamed`](https://t.me/abuzekeryamuhamed)):

1. **`arbaun-al-makkiyyah/` — አል-አርበዑነል መኪያህ ፊት-ተውሒድ ወስ-ሱናህ** (*الأربعون المكية في التوحيد والسنة*)
   - Author: **Dr. Sheikh Hussien ibn Muhammad Al-Sultiy Al-Ethiopiy** (حفظه الله)
   - **11 bundled offline audio lessons** (`4h 51m`)
   - **40-page bundled offline Arabic Kitab PDF** with Paper/Sepia/Night reading modes, zoom, page jump, and external open/share
   - Android Package: `com.ummahtech.welqitiy.arbaun`

2. **`al-wajibat/` — አል-ዋጂባቱል ሙተሐቲማት አል-መዕሪፋ** (*الواجبات المتحتمات المعرفة على كل مسلم ومسلمة*)
   - Author: **Sheikh Abdullah ibn Ibrahim Al-Qar'awi** (رحمه الله)
   - **10 bundled offline audio lessons** (`3h 36m`)
   - **33-page bundled offline Arabic Kitab PDF** with Paper/Sepia/Night reading modes, zoom, page jump, and external open/share
   - Android Package: `com.ummahtech.welqitiy.wajibat`

## GitHub Actions & Final APKs
Every push to `main` automatically builds **both** release APKs via [`.github/workflows/build-apk.yml`](.github/workflows/build-apk.yml) and publishes them in **GitHub Releases (`v1.0.0`)**:
- `Arbaun-Al-Makkiyyah-Abu-Zekeriya-Welqitiy-v1.0.0.apk`
- `Al-Wajibat-Abu-Zekeriya-Welqitiy-v1.0.0.apk`

## Local Development
```bash
# App 1
cd arbaun-al-makkiyyah && npm install && npx expo start

# App 2
cd al-wajibat && npm install && npx expo start
```
