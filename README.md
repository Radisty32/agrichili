# AgriChili Monitor

Repositori ini berisi seluruh berkas penelitian, referensi, dan kode sumber aplikasi **AgriChili Monitor** (aplikasi monitoring kelembaban tanah dan kontrol irigasi berbasis IoT pada budidaya cabai merah menggunakan Flutter).

## Judul Penelitian
> **Otomatisasi *Regression Testing* dan *Smoke Testing* pada Pengembangan Aplikasi AgriChili Monitor Menggunakan Flutter Test Framework**

## Struktur Repositori

```text
.
├── penelitian/   # Dokumen penelitian (PRD, test plan, laporan, hasil pengujian)
├── referensi/    # Daftar pustaka, jurnal/paper, dan dokumentasi pendukung
└── aplikasi/     # Kode sumber aplikasi Flutter (AgriChili Monitor) & automated tests
```

## Menjalankan Aplikasi & Pengujian

Semua perintah Flutter dijalankan dari dalam folder `aplikasi/`:

```bash
cd aplikasi
flutter pub get
flutter run
```

Untuk menjalankan analisis statis dan pengujian otomatis:

```bash
cd aplikasi
flutter analyze
flutter test
```
