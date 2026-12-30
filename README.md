# NekoFe Android

Aplikasi Android sederhana untuk membuka **https://nekofe.blogspot.com/** dengan tampilan pembungkus bergaya anime fansub.

## Fitur
- WebView khusus untuk situs NekoFe.
- Tema gelap dengan aksen pink, ungu, dan cyan.
- Tombol Kembali, Beranda, Muat Ulang, dan Bagikan.
- Indikator proses pemuatan halaman.
- Tampilan bantuan saat koneksi terputus.
- Tautan di luar Blogspot dibuka melalui browser/aplikasi yang sesuai.
- JavaScript, penyimpanan web, dan cookie diaktifkan untuk kompatibilitas Blogger.

## Membuat APK dengan Android Studio
1. Ekstrak folder proyek ini.
2. Buka folder `NekoFeAndroid` melalui Android Studio.
3. Tunggu proses Gradle Sync selesai dan pastikan SDK Android 35 terpasang.
4. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK debug akan tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Membuat APK lewat GitHub Actions
Proyek ini menyertakan workflow `.github/workflows/build-apk.yml`.
1. Buat repository GitHub baru dan unggah isi folder proyek ini ke branch `main`.
2. Buka tab **Actions** dan jalankan workflow **Build NekoFe APK** (atau push commit ke `main`).
3. Setelah selesai, unduh artifact **NekoFe-APK** dari halaman workflow run.

APK hasil `assembleDebug` ditandatangani dengan debug key Android dan dapat dipasang untuk pengujian. Untuk publikasi Play Store, buat build release dan tanda tangani dengan keystore milik sendiri.

## Pengaturan alamat situs
Alamat awal berada pada konstanta `HOME_URL` di:
`app/src/main/java/id/nekofe/app/MainActivity.java`
