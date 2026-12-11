PENGINGAT TUGAS + WIDGET ANDROID

Isi:
- Aplikasi HTML Pengingat Tugas sudah dimasukkan ke app/src/main/assets/index.html
- Widget layar utama Android menampilkan tugas terdekat.
- Saat aplikasi menyimpan perubahan daftar tugas (termasuk hasil impor PDF), data disalin ke penyimpanan Android dan widget diperbarui.

Cara build APK:
1. Instal Android Studio versi terbaru.
2. Buka folder PengingatTugasWidget.
3. Tunggu Gradle Sync selesai.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK biasanya ada di app/build/outputs/apk/debug/app-debug.apk.
6. Instal APK di HP Android.
7. Tekan lama layar utama > Widget > Pengingat Tugas > tarik widget ke layar utama.

Catatan:
- Widget memerlukan aplikasi Android ini, bukan file HTML yang dibuka langsung dari browser.
- Data jadwal yang sudah ada di localStorage browser lama tidak otomatis dipindahkan ke aplikasi Android. Impor ulang PDF di aplikasi Android agar widget terisi.
- Widget diperbarui saat aplikasi menyimpan daftar tugas. Klik widget untuk membuka aplikasi.
