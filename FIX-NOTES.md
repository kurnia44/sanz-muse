# Sanz Muse — catatan fix crash v1.4.7-fix, rename total v1.4.8

Rebuild agar tidak force close di HP Android/HyperOS baru (mis. Poco F8 Pro).
Upstream v1.4.6 (commit 0eb7a39) force close; perubahan di fork ini:

- compileSdk/targetSdk 34 -> 36, buildToolsVersion 36.0.0
- Android Gradle Plugin 8.7.3 -> 8.13.2, Kotlin 2.0.21 -> 2.2.21
- Compose BOM 2024.10.01 -> 2025.11.00, AndroidX WebKit 1.12.1 -> 1.14.0,
  core-ktx 1.17.0, activity-compose 1.11.0, lifecycle-runtime-ktx 2.9.4
- Release: minify/obfuscate R8 dan shrinkResources DIMATIKAN
  (tersangka crash di build release upstream)
- Pembuatan profil WebView (ProfileStore.getOrCreateProfile/setProfile)
  dibungkus runCatching dengan fallback, tidak lagi menjatuhkan aplikasi
  bila gagal di sebagian versi WebView/HyperOS
- lint checkReleaseBuilds dimatikan (lint vital AGP 8.13 crash dengan
  Kotlin 2.2.21; lint bukan bagian dari APK)
- Release tanpa keystore.properties memakai signing debug agar APK hasil
  build langsung bisa diinstal (tanda tangan beda dari rilis upstream,
  jadi uninstall versi lama dulu sebelum install)
- Heap Gradle dinaikkan ke 2 GB

Catatan: endpoint Muse Space (space.properties) tidak ada di repo upstream,
jadi fitur grup tidak terhubung di build dari source ini.

Build: JDK 17/21, `./gradlew assembleRelease`
