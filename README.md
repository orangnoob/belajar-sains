# SainsLab Android

Aplikasi Android untuk **SainsLab — Laboratorium Belajar Sains**. Project Android dibuat dengan Kotlin dan Android WebView untuk mempertahankan implementasi website beserta seluruh interaksi yang sudah ada.

## Fitur website yang dipertahankan

- Beranda dan ringkasan progres belajar.
- Materi Fisika, Biologi, dan Kimia dengan filter tingkat dan mata pelajaran.
- Pencarian materi.
- Halaman pembelajaran, konsep kunci, rumus, dan kuis per materi.
- Asesmen/ujian bertingkat, timer, navigasi soal, penilaian, dan pembahasan.
- Progres belajar, riwayat asesmen, pencapaian, serta reset progres.
- Penyimpanan progres otomatis melalui localStorage di perangkat.
- Layout responsif dan preferensi reduced motion.

Sumber website asli disimpan tanpa pemangkasan fitur di `app/src/main/assets/Sains.html`. Penambahan kecil pada JavaScript menyediakan navigasi tombol Back Android; alur website lainnya tetap dijalankan oleh kode sumber yang sama.

## Teknologi

- Kotlin
- Android WebView
- AndroidX Core dan SplashScreen
- Gradle Kotlin DSL
- GitHub Actions

## Build lokal

1. Siapkan JDK 17 dan Android SDK 35.
2. Buka repository ini di Android Studio.
3. Tunggu Gradle Sync selesai.
4. Jalankan `gradle assembleDebug` atau `gradle assembleRelease`.

APK release berada di `app/build/outputs/apk/release/app-release.apk`.

## GitHub Actions dan Latest Release

Workflow `.github/workflows/android.yml` berjalan otomatis ketika ada perubahan pada `app/**` atau konfigurasi build Android di branch `main`.

- Pull request menjalankan unit-test task dan build APK; hasilnya tersedia sebagai Actions Artifact.
- Push ke `main` yang menyentuh project Android menjalankan pemeriksaan dan build.
- Jika build berhasil, workflow membuat GitHub Release versi unik dan menandainya sebagai **Latest**.
- APK `SainsLab-x.y.z.apk` dilampirkan langsung pada GitHub Release.
- Build manual melalui `workflow_dispatch` menghasilkan Actions Artifact tanpa menerbitkan release.

APK CI menggunakan debug signing agar dapat dipasang untuk pengujian sideload. Sebelum distribusi Play Store, ganti ke release keystore privat melalui GitHub Actions Secrets. Jangan menyimpan keystore atau password di repository.

## Catatan teknis

Aplikasi memuat website lokal dari asset APK, bukan mengandalkan hosting website. Koneksi internet hanya diperlukan untuk font Google yang ditautkan website; font fallback sistem tetap tersedia jika offline. Data progres tetap berada di penyimpanan WebView pada perangkat dan tidak otomatis tersinkron antarperangkat.
