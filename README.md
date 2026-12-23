# PromoMotor (promosi_motor)

## Identitas Mahasiswa

- Nama: Adi Rifai Widodo
- NIM: 2305101034
- Kelas: 7B
- Program Studi: Teknik Informatika
- Mata Kuliah: Pemrograman Mobile
- Tahun Akademik: 2026/2027

## Deskripsi Proyek

**PromoMotor** (`promosi_motor`) adalah aplikasi Android native untuk mengelola dan menampilkan katalog promosi penjualan sepeda motor beserta informasi simulasi kredit.

- **Permasalahan yang ingin diselesaikan**: Calon pembeli sering kali kesulitan mendapatkan informasi harga OTR terbaru, rincian promo cicilan/DP ringan, serta estimasi angsuran secara cepat tanpa harus datang langsung ke dealer atau menunggu balasan manual dari sales.
- **Tujuan pengembangan**: Menyediakan aplikasi katalog promosi motor yang praktis dan informatif, lengkap dengan fitur perhitungan simulasi kredit otomatis dan tombol aksi cepat ke WhatsApp sales agar proses konsultasi maupun pemesanan menjadi lebih mudah.

## Fitur Aplikasi

1. **Manajemen Katalog Motor (CRUD)**: Tambah, ubah, dan hapus data unit motor (nama motor, harga OTR, spesifikasi, dan rincian promo).
2. **Perhitungan Simulasi Kredit Otomatis**: Menghitung estimasi DP (*Down Payment*), sisa pokok pinjaman, dan estimasi angsuran per bulan berdasarkan pilihan tenor tertentu.
3. **Daftar Promo Spesial**: Menampilkan informasi penawaran khusus seperti potongan tenor, cashback, atau bonus pembelian secara *real-time*.
4. **Integrasi Konsultasi via WhatsApp**: Tombol aksi cepat (*call-to-action*) yang otomatis mengarahkan calon pelanggan ke WhatsApp sales dengan format pesan pemesanan yang langsung terisi sesuai unit yang dipilih.
5. **Tampilan Katalog Berbasis RecyclerView**: Menampilkan daftar unit kendaraan secara efisien, dinamis, dan responsif menggunakan *adapter* kustom.
6. **Detail Informasi Unit & Cicilan**: Rincian lengkap mengenai varian motor (seperti line-up Yamaha Matic, Sport, dan Hybrid) beserta simulasi cicilannya.
7. **Halaman Informasi Dealer**: Profil singkat mengenai dealer tempat penawaran promo berlangsung.
8. **Penyimpanan Lokal**: Pengelolaan data katalog dan penawaran secara lokal di perangkat Android.

## Teknologi yang Digunakan

### Mobile
- Bahasa Pemrograman: Kotlin
- Framework: Android SDK dengan Jetpack Compose (Material 3), ViewModel, dan RecyclerView
- Tools: Android Studio, Gradle (Kotlin DSL), Android Emulator, Git & GitHub

### Backend (Jika ada)
- Tidak menggunakan backend/API terpisah (aplikasi berjalan secara *standalone* dengan penyimpanan lokal).

### Database (Jika ada)
- DBMS: SQLite (`SQLiteOpenHelper`)
- Nama Database: `promosi_motor.db` (database lokal)

## Arsitektur Aplikasi

Aplikasi ini menggunakan arsitektur lokal **MVVM** (*Model-View-ViewModel*) dengan lapisan penyimpanan SQLite tanpa server backend:

- **UI / View (`ui/`)**: Menampilkan katalog, detail unit, dialog CRUD, dan form simulasi kredit kepada pengguna serta meneruskan aksi ke ViewModel.
- **ViewModel (`MotorViewModel`)**: Mengelola logika bisnis (termasuk perhitungan simulasi kredit) dan menyediakan *state* data untuk tampilan.
- **Repository & Database (`data/`)**: `MotorRepository` dan `MotorDatabaseHelper` menjadi penghubung antara ViewModel dengan database lokal SQLite (`promosi_motor.db`) untuk operasi CRUD.
- **Model (`model/`)**: Merepresentasikan struktur data utama (`Motor` dan `SimulasiKredit`).
- **Integrasi Eksternal**: Saat tombol konsultasi ditekan, aplikasi menggunakan Android `Intent` untuk membuka aplikasi WhatsApp menuju nomor sales dengan pesan yang sudah terformat otomatis.

## Struktur Repository

- `uas/`: Source code dan file pendukung pengerjaan UAS.
  1. `uas/promosi_motor/`: Project utama Android Studio.
  2. `app/src/main/java/com/adirifai/promosi_motor/data/`: Akses database SQLite dan pengelolaan data lokal (`MotorDatabaseHelper`, `MotorRepository`).
  3. `app/src/main/java/com/adirifai/promosi_motor/model/`: Model data (`Motor`, `SimulasiKredit`).
  4. `app/src/main/java/com/adirifai/promosi_motor/ui/`: `MotorViewModel`, layar (*screens*), adapter (`MotorAdapter`), dialog, komponen, dan tema.
  5. `app/src/test/`: Unit test untuk perhitungan simulasi kredit dan angsuran.
  6. `uas/assets/images/` dan `uas/assets/icons/`: Aset gambar unit motor dan ikon aplikasi.
  7. `uas/screenshots/`: Bukti visual hasil implementasi aplikasi PromoMotor.

## Persyaratan Menjalankan Aplikasi

- Android Studio versi terbaru (mendukung Android Gradle Plugin 9.4.1 dan Kotlin 2.2.10).
- JDK yang disertakan Android Studio (JBR).
- Android SDK Platform 37 (`compileSdk`/`targetSdk` 37, `minSdk` 28).
- Android Emulator atau perangkat fisik dengan Android 9 (API 28) atau lebih baru.
- Koneksi internet saat sinkronisasi Gradle pertama kali.

## Cara Menjalankan Aplikasi

1. Clone repository:
   ```bash
   git clone [https://github.com/Jarwo093/2305101034-7B-PROJECT.git](https://github.com/Jarwo093/2305101034-7B-PROJECT.git)
