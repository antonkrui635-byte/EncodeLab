EncodeLab - proyek Android WebView
=================================

Isi:
- app/src/main/assets/index.html : aplikasi HTML/CSS/JS
- app/src/main/java/.../MainActivity.java : pembuka WebView Android
- .github/workflows/build-apk.yml : build APK otomatis di GitHub Actions

Cara menghasilkan APK:
1. Buat repository GitHub baru bernama EncodeLab.
2. Upload seluruh isi folder proyek ini ke repository (bukan folder ZIP-nya).
3. Buka tab Actions dan pilih "Build EncodeLab APK".
4. Tekan "Run workflow".
5. Tunggu proses selesai, buka hasil workflow, lalu unduh artifact "EncodeLab-debug-apk".
6. Ekstrak ZIP artifact dan ambil app-debug.apk.

Catatan:
- APK ini adalah build DEBUG yang ditandatangani otomatis oleh Android Gradle Plugin.
- Cocok untuk pengujian awal, bukan distribusi rilis.
- Kunci debug pada runner cloud tidak dijamin sama pada build berikutnya. Untuk pembaruan aplikasi jangka panjang, perlu release keystore tetap yang disimpan aman.
- Aplikasi berjalan lokal/offline; tidak meminta izin internet.
- Minimum Android: Android 6.0 (API 23).
