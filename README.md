# CAT SKD CPNS — Aplikasi Android

Isi aplikasi ada di `www/index.html` (sama dengan `CAT_9_v6.html`).
Setelah mengedit file itu, jalankan `npx cap sync android` supaya masuk ke proyek Android.

## Cara A — Tanpa Android Studio (build lewat GitHub)
1. Buat repository baru di GitHub, lalu upload seluruh isi folder ini.
2. Buka tab **Actions** > **Build APK** > tunggu sampai hijau (sekitar 5 menit).
3. Buka run yang selesai, unduh **CAT-SKD-debug-apk** di bagian Artifacts, ekstrak zip-nya.
4. Kirim `app-debug.apk` ke HP, lalu install (izinkan "Install dari sumber tidak dikenal").

## Cara B — Dengan Android Studio
1. Install Node.js 22+ dan Android Studio.
2. Di folder ini jalankan: `npm install` lalu `npx cap sync android`.
3. `npx cap open android`, tunggu Gradle selesai, lalu **Build > Build APK(s)**.
   Hasilnya di `android/app/build/outputs/apk/debug/app-debug.apk`.

## Mengganti nama / ID aplikasi / ikon
- Nama dan ID: `capacitor.config.json` (`appName`, `appId`), lalu `npx cap sync android`.
  Setelah aplikasi dipublikasikan, `appId` tidak boleh diganti lagi.
- Ikon: ganti `resources/icon-foreground.png` (dan `icon-background.png`), lalu `npm run icons`.

## Untuk Google Play
APK debug hanya untuk dipasang langsung. Untuk Play Store perlu build release
bertanda tangan (keystore) berformat AAB: **Build > Generate Signed Bundle / APK**.
