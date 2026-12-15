# Sanz Muse

Aplikasi Android native untuk menjalankan **banyak akun Muse (https://muse.ai)
dalam satu aplikasi** — ganti akun tinggal pilih kartu, tanpa keluar aplikasi,
tanpa login ulang. Setiap akun punya sesi login terpisah yang tetap tersimpan.

![Sanz Muse](assets/muse-multi-flyer.jpg)

## Unduh

APK terbaru ada di halaman **[Releases](https://github.com/kurnia44/sanz-muse/releases/latest)**.

- Package: `com.elsanz.sanzmuse`
- Minimal Android 8.0 (API 26), target SDK 36
- Update bisa dicek langsung dari dalam aplikasi (Pengaturan → Cek Update),
  mengarah ke repository ini

## Fitur

- **Multi akun terisolasi** — tiap kartu akun memakai profil WebView sendiri
  (AndroidX WebKit `ProfileStore`), cookie dan sesi login tidak tercampur
- **Ganti akun instan** — ketuk kartu atau geser, halaman terakhir tiap akun
  dipertahankan, tidak ada reload
- **Pantau kuota** — sisa kuota mingguan tiap akun terbaca otomatis dan
  ditampilkan di kartu serta halaman Monitor
- **Navbar floating Liquid Glass** — pill kaca melayang dengan blur backdrop
  asli, indikator kapsul kaca beranimasi pegas, dan bisa **digeser/drag
  menyusuri navbar** untuk berpindah tab seperti tab bar iOS, lengkap
  dengan haptic
- **Tema terang putih menyeluruh** — home, toolbar, navbar kaca putih, dan
  halaman Muse dibuat putih dengan teks gelap seperti tema terang aplikasi
  resmi Muse
- **Muse Space (grup antar akun)** — semua akun bisa saling baca dan balas di
  satu ruang grup melalui Cloudflare Worker milik sendiri (opsional, diatur
  sendiri oleh pengguna)
- **Notifikasi & badge** — pesan baru di akun lain muncul sebagai badge
- **Cek update dalam aplikasi** — dari GitHub Releases repository ini
- **Backup & Restore kartu akun** — ekspor/impor JSON dari Pengaturan

## Build dari source

```bash
./gradlew assembleRelease
```

Butuh JDK 17+ dan Android SDK 36. Tanpa `keystore.properties`, build release
memakai debug signing (lihat `keystore.properties.example` untuk signing
sendiri). Catatan teknis perbaikan ada di [`FIX-NOTES.md`](FIX-NOTES.md).

## Sumber asli & kredit

Sanz Muse adalah pengembangan dari proyek open-source
**[peraja/muse-multi](https://github.com/peraja/muse-multi)** (Muse Multi
v1.4.6) karya **peraja**, berlisensi MIT (lihat [`LICENSE`](LICENSE)).
Repository ini berdiri sendiri (bukan fork) atas permintaan pemiliknya,
dengan perbaikan dan fitur tambahan di bawah ini. Terima kasih kepada
peraja atas fondasi awalnya.

## Changelog

### v1.6.2 — Halaman Muse lebih putih
- Tema terang halaman Muse diputihkan lagi agar menyatu dengan header putih

### v1.6.1 — Geser halaman pindah tab
- Geser halaman ke kiri/kanan untuk berpindah tab (Akun, Monitor, Grup,
  Pengaturan), animasi mengikuti arah geseran

### v1.6.0 — Animasi tab & Backup/Restore
- Animasi ganti tab meluncur mengikuti arah tab seperti iOS, menyatu
  dengan drag navbar Liquid Glass
- **Backup & Restore kartu akun** dari Pengaturan: ekspor/impor file JSON
  berisi nama, warna, ikon, avatar, dan statistik kartu (sesi login tidak
  ikut terbawa; di perangkat sama sesi langsung tersambung)

### v1.5.2 — Tema terang putih
- Halaman Muse dibuat putih dengan teks gelap seperti tema terang aplikasi
  resmi (deteksi latar gelap + pembalikan warna cerdas, gambar tetap normal)
- Semua warna Sanz Muse putih: home, toolbar chat, navbar kaca putih
  dengan bayangan dan kontras tegas

### v1.5.1 — Perbaikan teks chat
- Mencabut suntikan tema yang membuat teks chat hilang (putih di atas putih)
- Navbar diberi bayangan dan border lebih tegas agar tidak menyatu dengan
  latar putih

### v1.5.0 — Semua latar putih
- Latar aplikasi, workspace, dan navbar menjadi putih
- Halaman Muse diarahkan ke tema terang

### v1.4.9 — Navbar floating Liquid Glass
- Navbar menjadi pill kaca melayang dengan blur backdrop asli (Haze),
  kilau specular, dan border gradien kaca
- Indikator tab kapsul kaca beranimasi pegas
- **Drag menyusuri navbar** untuk berpindah tab ala iOS + haptic
- Tombol tambah akun menjadi lingkaran kaca oranye

### v1.4.8 — Rename total jadi Sanz Muse
- Nama aplikasi, tampilan dalam, dan repository berganti menjadi Sanz Muse
- Package baru `com.elsanz.sanzmuse` (install dari nol)
- Cek update diarahkan ke repository ini, bukan repository aslinya

### v1.4.7-fix — Perbaikan force close
- Rebuild agar tidak force close di Android/HyperOS baru:
  compile/target SDK 34 → 36, AGP 8.13.2, Kotlin 2.2.21,
  Compose BOM 2025.11.00, AndroidX WebKit 1.14.0
- R8/minify dimatikan pada build release
- `ProfileStore` dibungkus `runCatching` dengan fallback agar kegagalan
  profil WebView tidak membuat aplikasi crash
