# Sanz Muse

Aplikasi Android native (Kotlin + Jetpack Compose + AndroidX WebKit `ProfileStore`)
untuk menjalankan banyak akun https://muse.ai dalam satu aplikasi, dengan sesi
login terpisah per akun. Ganti akun tinggal pilih kartu, tanpa keluar aplikasi.

- Package: `com.elsanz.sanzmuse`
- Minimal Android 8.0 (API 26), target SDK 36
- Versi saat ini: v1.4.8

## Build

```bash
./gradlew assembleRelease
```

Tanpa `keystore.properties`, build release memakai debug signing.
Lihat `FIX-NOTES.md` untuk catatan perbaikan force close dan perubahan dari
sumber awalnya.
