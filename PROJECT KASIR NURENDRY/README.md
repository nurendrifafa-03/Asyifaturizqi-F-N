# Kasir Laundry Nurendry

Aplikasi kasir laundry berformat PWA dan Android.

## Jalankan sebagai PWA

PWA memerlukan HTTPS atau localhost.

```powershell
npm install
npm start
```

Buka alamat yang ditampilkan terminal pada Chrome Android, lalu pilih menu browser **Tambah ke layar utama** atau **Instal aplikasi**.

## Bangun APK Android

Prasyarat:

- Node.js LTS
- Android Studio dan Android SDK
- Java 17

Setelah toolchain terpasang:

```powershell
npm install
npx cap add android
npm run build:android
```

APK debug akan tersedia di:

`android/app/build/outputs/apk/debug/app-debug.apk`

Untuk APK rilis, buka Android Studio, pilih aplikasi, lalu gunakan **Build > Generate Signed Bundle / APK**.
