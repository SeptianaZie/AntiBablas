# AntiBablas v1.1

Alarm lokasi perjalanan untuk Android. Dikembangkan untuk penumpang yang ingin diingatkan sebelum titik turun. **[SeptianaZie](https://www.facebook.com/SeptianaZie) | ZieTech Creatives**

## Buka di Android Studio

1. Ekstrak ZIP, pilih **File → Open**, lalu pilih folder **AntiBablas** yang memuat `settings.gradle`.
2. Gunakan Gradle JDK 17, SDK Platform 35 dan Android SDK Build Tools 35.0.0. Gradle Wrapper 8.9 disertakan.
3. Jalankan Gradle Sync dengan internet untuk mengunduh dependensi, pilih modul **app**, lalu Run di emulator atau perangkat Android 8 ke atas.
4. Untuk membangun lewat terminal, jalankan `./gradlew testDebugUnitTest assembleDebug` (Windows: `gradlew.bat testDebugUnitTest assembleDebug`). Hasilnya di `app/build/outputs/apk/debug/app-debug.apk`.

## Rilis GitHub

Versi 1.1 memakai versionCode 8. Buat APK release bertanda tangan lewat Build → Generate Signed Bundle / APK. Simpan keystore dan kata sandi di luar repositori. Build debug memakai akhiran paket .uji2 dan terpisah dari release.

Buat rilis publik di SeptianaZie/AntiBablas dengan tag v1.1 dan lampirkan APK release. Jika alamat repositori berubah, sesuaikan REPO di GithubRelease.java sebelum build. Untuk pembaruan berikutnya, naikkan versionCode dan versionName, gunakan paket serta kunci yang sama, lalu terbitkan rilis stabil baru dengan tag sesuai versi, misalnya v1.2. Pengaturan → Periksa pembaruan GitHub membuka halaman unduhan jika ada versi lebih baru.

## Perubahan versi 1.1

- Nama aplikasi AntiBablas dan konfirmasi keluar dari Beranda.
- Tujuan dalam jarak 20 meter menggunakan kembali rute yang sama. Jadwal lama dengan jam berbeda dikelompokkan di satu kartu. Hari untuk jam yang sama digabungkan.
- Daftar fitur dan tautan pengembang di Pengaturan → Tentang.
- Pemeriksaan pembaruan manual melalui GitHub Releases.

## Struktur

- app/src/main/java/id/septianazie/antibablas berisi UI native Java, pemilihan lokasi, SQLite rute dan jadwal, pengingat, pemantauan GPS, alarm, dan peta mini.
- MainActivity mengatur tab dan navigasi. Screen mengatur tema dan header. JourneyBar menggambar garis progres beserta penanda mobil dari res/drawable/car_marker.xml. TripService memasok progres untuk Beranda dan notifikasi.
- app/src/main/res berisi ikon vektor, gambar launcher dan splash, nada cadangan, gaya UI, dan layout notifikasi. app/src/test berisi pengujian logika perjalanan.

## Uji perjalanan

Pilih tujuan di Beranda, izinkan lokasi presisi dan notifikasi, lalu tunggu GPS. Jarak adalah jarak lurus ke pin. Garis hijau menunjukkan kemajuan dari posisi pertama sampai batas radius. Ikon mobil muncul setelah ada posisi yang cukup akurat. Buka notifikasi yang diperluas untuk melihat penanda mobil.

Smart GPS memakai interval adaptif 2–45 detik. Tes nada dan volume aplikasi di Pengaturan → Nada dering. Pengingat jadwal mengajak pengguna memulai perjalanan. Dukungan pop-up layar penuh, volume efektif, dan pemantauan layar terkunci bergantung pada izin dan pengaturan daya/audio perangkat.

Peta memuat ubin OpenStreetMap via osmdroid. Saran tempat menggunakan Geocoder Android dan Photon dengan kata pencarian serta titik tengah peta. Peta wilayah baru dan pencarian daring memerlukan internet; pemantauan jarak ke titik tersimpan menggunakan GPS perangkat.

Data peta © OpenStreetMap contributors — https://www.openstreetmap.org/copyright
