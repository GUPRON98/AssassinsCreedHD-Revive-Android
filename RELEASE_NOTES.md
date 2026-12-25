# Assassin's Creed: Altaïr's Chronicles HD — Revive Edition v1.0.17 (ARM64 / Android 16)

Build terbaru **Assassin's Creed: Altaïr's Chronicles HD — Revive Edition (`v1.0.17`)** untuk Android 64-bit (`arm64-v8a`), kini mendukung hingga **Android 16 (API 36)**!

## Fitur & Perbaikan Utama
- **Support Android 16 (`targetSdk 36`)**: Dilengkapi **16 KB ZIP alignment (`zipalign -P 16`)**, `enableOnBackInvokedCallback="false"` agar tombol Back tetap normal, `max_aspect 3.0`, dan tanda tangan APK v1 + v2 + v3.
- **Kompatibel Android 64-bit Modern (`arm64-v8a`)**: Runtime `libassissinscreed.so` berbasis **Dynarmic A32**, lancar di HP 64-bit-only.
- **All-in-One APK (~121 MB) & Fix Ekstraksi**: Semua **1.281 file** data & audio game ada di dalam APK. Memperbaiki bug filter `".."` yang sebelumnya melewati 21 file audio (`raw_XXXX...).ogg`) dan memicu ekstrak ulang 176 MB di setiap buka game.
- **Intro Gameloft Fullscreen Penuh**: Menggunakan `FullscreenVideoView` agar video intro tampil penuh tanpa bar hitam di pinggir layar lebar.
- **Immersive Fullscreen & Cutout**: Status bar / nav bar tetap terkunci saat bermain + dukungan layar penuh sampai notch (`shortEdges`).
- **Tekstur PVRTC → RGBA + Trilinear & 16x Anisotropic Filtering**: Memperbaiki tekstur putih polos di GPU Mali & membuat tekstur lebih tajam dengan FPS tetap lancar.

---

## English Release Notes

Latest **Assassin's Creed: Altaïr's Chronicles HD — Revive Edition (`v1.0.17`)** build for 64-bit Android (`arm64-v8a`), now supporting up to **Android 16 (API 36)**!

### Highlights & Fixes
- **Android 16 Ready (`targetSdk 36`)**: **16 KB ZIP page-aligned (`zipalign -P 16`)**, `enableOnBackInvokedCallback="false"` for proper Back button handling, `max_aspect 3.0`, and v1 + v2 + v3 APK signatures.
- **Modern 64-bit Android Support (`arm64-v8a`)**: Native `libassissinscreed.so` powered by **Dynarmic A32**, running smoothly on 64-bit-only devices.
- **All-in-One APK (~121 MB) & Extraction Fix**: All **1,281 game & audio files** bundled inside the APK. Fixed the `".."` path filter bug that skipped 21 valid `.ogg` files (`raw_XXXX...).ogg`) and triggered a 176 MB re-extraction on every launch.
- **Fullscreen Gameloft Intro**: Added `FullscreenVideoView` so the intro video fills wide screens edge-to-edge without black bars.
- **Locked Immersive Fullscreen & Cutout Support**: Keeps system bars hidden after notifications/focus changes, with `shortEdges` cutout support.
- **PVRTC → RGBA Decoder + Trilinear & 16x Anisotropic Filtering**: Fixes white/missing textures on Mali GPUs while keeping smooth FPS.

## Download
- `AssassinsCreedHD-v1.0.17-Android16.apk` (`com.gameloft.android.GAND.GloftACHP`, `arm64-v8a`, Android 5.0 – Android 16)
