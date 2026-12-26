# TimeKerja Android

Project Android Studio untuk membungkus `index.html` TimeKerja menjadi aplikasi Android berbasis WebView.

## Fitur yang dibawa
- Foto dengan overlay timestamp, petugas, proyek, keterangan, lokasi dan koordinat
- Kamera depan/belakang
- Pilih foto dari perangkat
- Absensi masuk/pulang dan riwayat
- Laporan pekerjaan
- Rekaman video
- Checklist pekerjaan
- Galeri foto lokal
- Penyimpanan data menggunakan IndexedDB pada WebView

## Cara membuat APK
1. Ekstrak ZIP ini.
2. Buka folder `TimeKerjaAndroid` melalui Android Studio.
3. Tunggu Gradle Sync selesai (memerlukan internet untuk mengunduh Android Gradle Plugin dan AndroidX WebKit).
4. Pilih **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
5. APK debug biasanya tersedia di `app/build/outputs/apk/debug/app-debug.apk`.

## Catatan penting
- Minimum Android 6.0 (API 23); target compile SDK 35.
- Saat pertama dibuka, izinkan kamera, mikrofon, dan lokasi. Kamera/GPS juga dapat meminta izin saat fitur dipakai.
- Reverse geocoding alamat menggunakan layanan Nominatim/OpenStreetMap dan memerlukan koneksi internet.
- Data foto, absensi, laporan, dan checklist disimpan lokal di penyimpanan WebView pada perangkat. Hapus data aplikasi dapat menghapus data lokal.
- Project ini berisi sumber aplikasi Android Studio, **bukan file APK yang sudah dikompilasi**. Lingkungan pembuatan saat ini tidak memiliki Android SDK/Gradle untuk menghasilkan dan menguji APK secara langsung.


## Membuat APK tanpa Android Studio (GitHub Actions)
1. Buat akun GitHub gratis di https://github.com jika belum punya.
2. Buat repository baru bernama `TimeKerja` (boleh Private).
3. Unggah seluruh isi folder project ini ke repository (termasuk folder `.github`).
4. Buka tab **Actions**, pilih workflow **Build TimeKerja APK**, lalu tekan **Run workflow** jika belum berjalan otomatis.
5. Setelah proses selesai, buka hasil run yang berstatus berhasil.
6. Di bagian **Artifacts**, unduh `TimeKerja-APK.zip`, ekstrak, lalu instal `app-debug.apk` di HP Android.
