# Website QA Helper

Aplikasi Android sederhana untuk membantu audit website sekolah pada lingkungan staging/pengujian yang memang diizinkan.

## Fitur
- Toggle ON/OFF tombol shortcut di dalam aplikasi.
- Tahan tombol selama 5 detik untuk membuka panel kecil.
- Pilih topik QA: tampilan mobile, tautan rusak, aksesibilitas, atau error umum.
- Tombol centang membuka pencarian Google di browser.

## Batasan yang disengaja
Aplikasi ini tidak membuat overlay tersembunyi di atas aplikasi ujian, tidak menyamarkan proses, dan tidak melewati deteksi atau pengawasan ExamBro/CBT. Panel hanya tampil di dalam aplikasi QA ini.

## Build APK melalui GitHub Actions
1. Buat repository GitHub baru dan upload seluruh isi ZIP ini.
2. Buka tab **Actions**.
3. Jalankan workflow **Build Android APK** (atau tunggu workflow berjalan setelah push).
4. Buka hasil run, lalu unduh artifact `website-qa-helper-debug-apk`.

Build memakai Capacitor dan Android Gradle Plugin melalui GitHub Actions.
