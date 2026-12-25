# Assassin's Creed: Altaïr's Chronicles HD — Revive Edition (ARM64 Android)

Port/revival **Assassin's Creed: Altaïr's Chronicles HD** (Gameloft) untuk perangkat **Android modern 64-bit (`arm64-v8a`)** — kini berjalan mulus di **Android 5.0 hingga Android 16** (termasuk HP 64-bit-only!) berkat runtime **ARM64 + Dynarmic A32**, lengkap dengan **decoder tekstur PVRTC → RGBA** (lancar di GPU Mali, Adreno, PowerVR, Tensor, Exynos), **trilinear + 16x Anisotropic Filtering**, **Intro Gameloft Fullscreen**, serta **All-in-One APK** tanpa ribet OBB!

![Assassin's Creed HD Revive - Gameplay](screenshots/gameplay-1.jpg)

## Screenshot

| | |
| --- | --- |
| ![Gameplay 1](screenshots/gameplay-1.jpg) | ![Gameplay 2](screenshots/gameplay-2.jpg) |
| ![Gameplay 3](screenshots/gameplay-3.jpg) | |

*Diambil langsung di HP Android 64-bit (GPU Mali, layar penuh).*

---

## Kredit & Apresiasi

- **Ubisoft & Gameloft** — Pengembang & penerbit asli *Assassin's Creed: Altaïr's Chronicles HD*.
- **RedMemories** — Inspirasi & basis preservasi game mobile klasik untuk Android 64-bit modern.
- **Dynarmic Contributors** — Atas engine JIT ARM32-ke-ARM64 (`Dynarmic A32`) yang memungkinkan game klasik 32-bit hidup kembali di perangkat Android 64-bit modern.

---

## Showcase Fitur Utama

- **Kompatibel Penuh Android 64-bit hingga Android 16 (`arm64-v8a`, `targetSdk 36`)**:
  - Runtime native `libassissinscreed.so` berbasis **Dynarmic A32** sehingga bisa diinstal & dimainkan di HP Android modern 64-bit-only.
  - Mendukung **Android 16** (`targetSdk 36`, **16 KB ZIP alignment**, `enableOnBackInvokedCallback="false"` agar tombol/gesture Back tetap berfungsi di dalam game, dan `max_aspect 3.0`).
- **All-in-One APK (~121 MB, Tanpa OBB Manual)**:
  - Seluruh **1.281 file** data & audio game sudah terpaket di dalam APK (`assets/gamedata.zip`) dan diekstrak otomatis saat pertama kali dibuka ke penyimpanan privat aplikasi (`Android/data/.../files/`) — aman untuk Scoped Storage Android 10–16 tanpa perlu izin storage manual.
  - Bug ekstraksi ulang tiap buka game & 21 file audio hilang (`raw_XXXX...).ogg`) sudah diperbaiki.
- **Perbaikan Grafis & Tekstur Modern**:
  - **Software Decoder PVRTC → RGBA** untuk semua format PVRTC (`0x8c00`–`0x8c03`), memperbaiki bug karakter & cutscene putih polos di GPU Mali/modern.
  - **Trilinear Mipmap + 16x Anisotropic Filtering** untuk tampilan tekstur lebih tajam.
- **Layar Penuh & Intro Fullscreen**:
  - **Intro Video Gameloft Fullscreen Penuh** (`FullscreenVideoView`) tanpa bar hitam kiri/kanan di layar rasio lebar (20:9 / 21:9).
  - Dukungan **display cutout / notch (`shortEdges`)** dan **immersive mode terkunci** agar status bar / nav bar tidak nyangkut saat bermain.
- **Offline & Bersih**: Tidak memerlukan layanan online Gameloft / downloader lama.

## Info Build Terbaru

| Detail | Nilai |
| --- | --- |
| **Nama Aplikasi** | Assassin's Creed HD (Revive Edition) |
| **Package ID** | `com.gameloft.android.GAND.GloftACHP` |
| **Versi** | `1.0.17` (`versionCode 117`) |
| **Ukuran APK** | ~121 MB *(All-in-One, sudah termasuk 1.281 file data game)* |
| **Kompatibilitas Android** | Android 5.0 (API 21) – **Android 16 (API 36)** |
| **Arsitektur** | `arm64-v8a` |

## Cara Menggunakan

1. Unduh **`AssassinsCreedHD-v1.0.17-Android16.apk`** dari halaman **Releases**.
2. Instal APK di perangkat Android Anda (aktifkan izin instalasi dari sumber tidak dikenal jika diminta).
3. Buka game — pada pembukaan pertama, data game (1.281 file) akan diekstrak otomatis dalam beberapa detik. Setelah itu game langsung berjalan tanpa ekstrak ulang.

---

## English Version

**Assassin's Creed: Altaïr's Chronicles HD — Revive Edition** brings the classic Gameloft *Assassin's Creed HD* back to life on **modern 64-bit Android (`arm64-v8a`)** devices (**Android 5.0 up to Android 16 / API 36**, including 64-bit-only phones) via a native **ARM64 + Dynarmic A32** runtime!

### Credits & Thanks

- **Ubisoft & Gameloft** — Original creators of *Assassin's Creed: Altaïr's Chronicles HD*.
- **RedMemories** — Preservation work & inspiration for reviving classic delisted mobile games.
- **Dynarmic Contributors** — For the ARM32-to-ARM64 JIT (`Dynarmic A32`) runtime powering 32-bit compatibility on modern 64-bit Android devices.

### Key Features

- **Modern 64-bit & Android 16 Support (`arm64-v8a`, `targetSdk 36`)**:
  - Powered by `libassissinscreed.so` with **Dynarmic A32**, running smoothly on modern 64-bit-only Android phones.
  - **Android 16 ready**: `targetSdkVersion 36`, **16 KB ZIP page alignment**, `enableOnBackInvokedCallback="false"` for proper in-game Back handling, and `max_aspect 3.0`.
- **All-in-One APK (~121 MB, No External OBB)**:
  - All **1,281 game & audio files** are bundled inside the APK and extracted automatically on first launch into scoped-storage-safe app storage (`getExternalFilesDir`).
  - Fixed the bug that skipped 21 valid `.ogg` audio files (`raw_XXXX...).ogg`) and caused a full 176 MB re-extraction on every launch.
- **Modern Graphics & Texture Fixes**:
  - Built-in **PVRTC → RGBA software decoder** fixing white/missing textures on Mali and other modern GPUs.
  - **Trilinear Mipmaps + 16x Anisotropic Filtering** for sharper visuals.
- **True Fullscreen Experience**:
  - **Fullscreen Gameloft Intro Video** (`FullscreenVideoView`) with no side black bars on tall/wide screens.
  - Edge-to-edge **display cutout (`shortEdges`)** support and locked **sticky immersive mode**.
- **Fully Offline**: No legacy Gameloft online checks or external downloader required.

### How to Use

1. Download **`AssassinsCreedHD-v1.0.17-Android16.apk`** from **Releases**.
2. Install the APK on your 64-bit Android device (`arm64-v8a`).
3. Launch the game — first launch unpacks all 1,281 game files automatically, then subsequent launches start immediately.
