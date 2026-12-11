# Pengingat Tugas — Android + Widget

Aplikasi Android yang membungkus aplikasi Pengingat Tugas HTML dan menyediakan widget layar utama untuk menampilkan tugas terdekat.

## Build APK langsung melalui GitHub (tanpa Android Studio)

1. Buat repository baru di https://github.com/new.
2. Beri nama misalnya `pengingat-tugas-widget`.
3. Pilih **Public** atau **Private**, lalu tekan **Create repository**.
4. Ekstrak ZIP proyek ini di HP/komputer.
5. Unggah seluruh isi folder proyek ke repository GitHub (bukan folder ZIP-nya). Pastikan `.github/workflows/build-apk.yml` ikut terunggah.
6. Buka tab **Actions** pada repository. Pilih workflow **Build APK Pengingat Tugas**.
7. Tekan **Run workflow** jika belum berjalan otomatis. Tunggu sampai proses selesai dengan tanda centang hijau.
8. Buka hasil workflow, cari bagian **Artifacts**, lalu unduh `Pengingat-Tugas-APK`.
9. Ekstrak artifact ZIP dan instal `app-debug.apk` di HP Android.

Setiap perubahan yang diunggah ke branch `main` akan memicu build APK baru secara otomatis.

## Memasang widget

Setelah APK dipasang:
1. Buka aplikasi setidaknya sekali.
2. Impor PDF jadwal di aplikasi Android.
3. Kembali ke layar utama HP.
4. Tekan lama area kosong layar utama.
5. Pilih **Widget** → **Pengingat Tugas**.
6. Tarik widget ke layar utama.

## Catatan

- Build GitHub menghasilkan APK debug yang bisa dipasang untuk uji coba; bukan rilis Play Store.
- Aplikasi HTML menyimpan data jadwal secara lokal. Impor ulang PDF di aplikasi Android agar data tersedia untuk widget.
- Widget diperbarui ketika aplikasi menyimpan perubahan daftar tugas.
- Jika workflow gagal, buka log langkah **Build APK** dan bagikan pesan errornya untuk diperbaiki.
