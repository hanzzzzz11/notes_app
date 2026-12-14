# Notes App - Flutter

Aplikasi Notes App sederhana yang dibuat menggunakan Flutter dan bahasa pemrograman Dart.

Aplikasi ini memungkinkan pengguna untuk membuat, melihat, mengedit, dan menghapus catatan.

## Identitas Pengembang

- Nama: Reyhan Djorkaef S.P
- Kelas: XI PPLG 1

## Teknologi yang Digunakan

- Flutter
- Dart
- Provider (State Management)

## Fitur Aplikasi

1. Menambahkan catatan baru.
2. Menampilkan daftar catatan.
3. Mengedit catatan.
4. Menghapus catatan.
5. Validasi form agar judul dan konten tidak kosong.
6. Navigasi menggunakan Navigator dan Named Routes.
7. Menggunakan StatelessWidget dan StatefulWidget.

## Struktur Folder

```text
lib/
├── main.dart
├── models/
│   └── note_model.dart
├── providers/
│   └── note_provider.dart
├── pages/
│   ├── home_page.dart
│   └── add_note_page.dart
└── widgets/
    └── note_card.dart
```

## Cara Menjalankan Aplikasi

1. Clone repository ini.
2. Buka folder project menggunakan VS Code.
3. Jalankan perintah:

```bash
flutter pub get
```

4. Jalankan aplikasi:

```bash
flutter run -d chrome
```

## State Management

Aplikasi menggunakan Provider dengan ChangeNotifier untuk mengelola data catatan dan memperbarui tampilan ketika terjadi perubahan.

## Catatan

Data catatan pada versi ini disimpan sementara selama aplikasi berjalan dan belum menggunakan database permanen.

## Deskripsi

Project ini dibuat untuk memenuhi tugas praktikum Flutter mengenai StatelessWidget, StatefulWidget, navigasi, routing, dan state management menggunakan Provider.
