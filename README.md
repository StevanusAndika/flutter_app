# Aplikasi Flutter untuk Latihan

## Deskripsi Proyek

Proyek ini merupakan sebuah aplikasi Flutter dasar yang dikembangkan untuk keperluan pembelajaran dan latihan pengembangan aplikasi mobile. Aplikasi ini dirancang khusus untuk menampilkan gambar preview sebagai bagian dari materi praktikum.

## Gambaran Aplikasi

![Pratinjau Aplikasi](preview.jpg)

## Tujuan Pembelajaran

- Memahami struktur dasar project Flutter
- Mempelajari manajemen assets dan resources
- Mengimplementasikan penampilan gambar dalam aplikasi
- Mengembangkan keterampilan dasar pengembangan UI dengan Flutter

## Prasyarat

Sebelum menjalankan proyek ini, pastikan perangkat Anda telah memenuhi persyaratan berikut:

- Flutter SDK terinstal (versi terbaru direkomendasikan)
- Editor kode (VS Code atau Android Studio dengan plugin Flutter)
- Emulator atau perangkat fisik yang terkoneksi

## Panduan Instalasi

### Langkah 1: Persiapan Environment
Pastikan environment development Flutter telah terkonfigurasi dengan benar dengan menjalankan perintah:
```bash
flutter doctor
```

### Langkah 2: Clone/Download Proyek
Unduh atau clone repository ini ke dalam direktori lokal Anda.

### Langkah 3: Install Dependencies
Jalankan perintah berikut untuk mengunduh semua dependencies yang diperlukan:
```bash
flutter pub get
```

### Langkah 4: Menjalankan Aplikasi
Jalankan aplikasi pada perangkat yang terhubung dengan perintah:
```bash
flutter run
```

## Struktur Project

```
flutter_app/
├── android/                 # File konfigurasi Android
├── ios/                   # File konfigurasi iOS
├── lib/                   # Source code utama
│   └── main.dart          # Entry point aplikasi
├── assets/                # Direktori assets
│   └── preview.jpg        # File gambar preview
├── test/                  # File testing
├── pubspec.yaml           # Konfigurasi dependencies dan assets
└── README.md              # Dokumentasi proyek
```

## Konfigurasi Assets

Pastikan file `pubspec.yaml` telah dikonfigurasi dengan benar untuk menginclude assets:

```yaml
flutter:
  assets:
    - assets/preview.jpg
```

## Sumber Belajar

Untuk mempelajari lebih lanjut tentang pengembangan Flutter, disarankan untuk mengakses sumber daya berikut:

- [Dokumentasi Resmi Flutter](https://docs.flutter.dev/)
- [Codelab: Membuat Aplikasi Flutter Pertama](https://docs.flutter.dev/get-started/codelab)
- [Cookbook: Contoh-contoh Flutter](https://docs.flutter.dev/cookbook)
- [Referensi API Lengkap](https://api.flutter.dev/)

## Troubleshooting

Jika mengalami masalah dalam menjalankan proyek, pastikan:

1. Flutter SDK telah terinstal dengan benar
2. Versi Flutter compatible dengan project
3. Semua dependencies telah terinstall
4. File assets telah dikonfigurasi di pubspec.yaml

## Kontribusi

Proyek ini ditujukan untuk tujuan edukasi. Silakan gunakan sebagai bahan pembelajaran dan pengembangan keterampilan pengembangan aplikasi mobile menggunakan Flutter.

## Lisensi

Proyek ini disediakan untuk keperluan edukasi dan dapat digunakan secara bebas untuk proses pembelajaran.

---

**Catatan**: Pastikan untuk selalu mengacu pada [dokumentasi resmi Flutter](https://docs.flutter.dev/) untuk informasi terkini tentang pengembangan aplikasi dengan Flutter.