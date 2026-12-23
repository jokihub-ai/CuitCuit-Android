# Cuit Cuit — Aplikasi Android (Kotlin WebView)

Project Android Studio siap pakai untuk membungkus web app **Cuit Cuit** menjadi aplikasi Android (APK / AAB).

## Fitur yang Sudah Disiapkan
- Ikon aplikasi & warna tema langsung mengikuti `Cuit Cuit` (`#0f766e` & `#f5f8f7`)
- **Panggilan Suara & Video (WebRTC)**: izin kamera & mikrofon otomatis diteruskan ke WebView
- **Upload file & gambar**: pemilih file/galeri terintegrasi (`onShowFileChooser`)
- **Unduhan file**: dukungan `DownloadManager` (misal cadangan JSON / QR Gift)
- **Tarik untuk muat ulang** (`SwipeRefreshLayout`) & bilah progres loading
- **Navigasi tombol kembali** (kembali ke halaman sebelumnya sebelum keluar)
- **Tampilan offline** dalam Bahasa Indonesia lengkap dengan tombol *Coba Lagi*
- **GitHub Actions** siap pakai untuk build APK otomatis di cloud

## 1. Ubah URL Server (Wajib)
Buka file `app/build.gradle.kts`, lalu ubah baris berikut sesuai alamat server Cuit Cuit kamu yang sudah di-deploy (misalnya di Vercel):

```kotlin
buildConfigField("String", "APP_URL", "\"https://cuit-cuit.vercel.app\"")
```

## 2. Cara Build APK di Android Studio
1. Buka **Android Studio** (versi terbaru direkomendasikan).
2. Pilih **Open** dan arahkan ke folder `CuitCuit-Android`.
3. Tunggu proses *Gradle Sync* selesai.
4. Untuk membuat APK uji coba: klik **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. File APK akan tersedia di `app/build/outputs/apk/debug/app-debug.apk`.
6. Untuk upload ke Google Play Store: klik **Build → Generate Signed Bundle / APK → Android App Bundle (AAB)**.

## 3. Cara Build APK Tanpa Android Studio (via GitHub Actions)
1. Upload isi folder `CuitCuit-Android` ke repository GitHub kamu.
2. Buka tab **Actions** → pilih **Build Cuit Cuit Android APK** → klik **Run workflow**.
3. Setelah selesai, unduh file **CuitCuit-Debug-APK** di bagian *Artifacts*.

## Catatan Login Google (OAuth)
Google membatasi sebagian login Google OAuth di dalam WebView standar. Pengguna tetap dapat masuk dengan **Email + Kata Sandi manual** secara langsung. Pastikan `BETTER_AUTH_URL` di Vercel sama persis dengan `APP_URL` di project ini.
