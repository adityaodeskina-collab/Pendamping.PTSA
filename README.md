# APLIKASI PTSA – JATAYU SMART FARM (v1.1.0)

Asisten digital pertanian offline-first untuk petani Pulau Jawa (Flutter, Android).

## Mendapatkan APK
1. Unggah folder ini ke repositori GitHub (cabang `main`).
2. Buka tab **Actions** → workflow **Build APK Android** → tunggu hingga hijau.
3. Unduh APK dari bagian **Artifacts** pada run tersebut, atau dari **Releases** (`PTSA-Jatayu-Smart-Farm-v1.1.0.apk`).
4. Pindahkan berkas ke Android dan pasang. Bila diminta, izinkan "Instal aplikasi tidak dikenal".

## Membangun manual (opsional)
```
flutter create --org id.jatayusmartfarm --project-name aplikasi_ptsa --platforms android .
python3 tools/patch_gradle.py
cp tools/android_overlay/app/src/main/AndroidManifest.xml android/app/src/main/AndroidManifest.xml
flutter pub get
flutter build apk --release
```

## Struktur
- `lib/data` – model dan SQLite (sinkronisasi antrean, backup & restore JSON)
- `lib/domain/services` – kalender agronomi, HPP/BEP, notifikasi, GPS, laporan PDF/Excel
- `lib/presentation` – layar dan widget
- `assets/data` – database komoditas dan wilayah Pulau Jawa

## Catatan
Dosis dan jadwal pemupukan bersifat acuan umum. Sesuaikan dengan hasil uji tanah dan anjuran penyuluh (BPP) setempat.
