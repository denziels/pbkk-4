# Laporan Latihan — Pemrograman Berbasis Kerangka Kerja

## Identitas Mahasiswa
* **Nama:** Denzel Daniels
* **NRP:** 5025241228
* **Mata Kuliah:** Pemrograman Berbasis Kerangka Kerja (PBKK)

---

## Latihan 4: Student Registration App (XAML & Operasi CRUD)

### Deskripsi Latihan
Latihan ini berfokus pada pengembangan aplikasi desktop **Student Registration App** berbasis **.NET 8** menggunakan bahasa pemrograman **C#** dan antarmuka berbasis **XAML**. Aplikasi dirancang untuk mengelola pencatatan data registrasi mahasiswa secara interaktif dengan menerapkan operasi **CRUD** (*Create, Read, Update, Delete*) lengkap beserta validasi input dan konfirmasi penghapusan data.

### Langkah-Langkah Pengerjaan

#### 1. Inisialisasi Proyek & Struktur Direktori
Membuat kerangka proyek aplikasi desktop .NET 8 melalui terminal dengan struktur berkas utama sebagai berikut:
```
StudentRegistrationApp/
├── App.axaml / App.xaml
├── App.axaml.cs / App.xaml.cs
├── MainWindow.axaml / MainWindow.xaml
├── MainWindow.axaml.cs / MainWindow.xaml.cs
├── StudentRegistrationApp.csproj
└── README.md
```

### 2. Perancangan Antarmuka Pengguna (XAML)

Tata letak antarmuka pada `MainWindow` disusun menggunakan kontainer `Grid` yang membagi jendela aplikasi menjadi dua panel utama secara berdampingan:

1. **Panel Kiri — Formulir Registrasi Mahasiswa:**
   * **`txtNrp` (`TextBox`):** Kolom masukan untuk Nomor Registrasi Pokok (NRP) mahasiswa.
   * **`txtNama` (`TextBox`):** Kolom masukan untuk nama lengkap mahasiswa.
   * **`cmbProdi` (`ComboBox`):** Pilihan program studi (Teknik Informatika, Sistem Informasi, Sains Data, Teknik Komputer, dan Rekayasa Perangkat Lunak).
   * **`rbLaki` & `rbPerempuan` (`RadioButton`):** Pilihan jenis kelamin mahasiswa.
   * **`btnSimpan` & `btnReset` (`Button`):** Tombol aksi untuk menyimpan data baru/pembaruan serta membersihkan isian formulir.

2. **Panel Kanan — Daftar Mahasiswa Terdaftar:**
   * **`lstMahasiswa` (`ListBox`):** Komponen daftar yang menggunakan `ItemTemplate` kustom untuk menampilkan rincian data setiap mahasiswa beserta tombol aksi cepat **Edit** dan **Hapus** di setiap barisnya.

---

### 3. Implementasi Logika Aplikasi & Operasi CRUD

Pemrosesan interaksi pengguna dan pengelolaan data diimplementasikan pada file *code-behind* `MainWindow`:

* **Validasi Input (`ValidateInput`):** Memastikan seluruh kolom wajib (NRP, Nama, Program Studi, dan Jenis Kelamin) telah diisi dengan benar sebelum data disimpan atau diperbarui, serta menampilkan dialog peringatan jika terdapat kolom yang kosong.
* **Read (`SeedInitialData`):** Memuat contoh data awal mahasiswa ke dalam daftar secara otomatis saat aplikasi pertama kali dijalankan.
* **Create (`BtnSimpan_Click`):** Membaca nilai dari seluruh kontrol form, memformat data mahasiswa, lalu menambahkannya ke dalam daftar ketika aplikasi berada pada mode tambah data baru (`editingIndex == -1`).
* **Update (`BtnItemUpdate_Click` & `BtnSimpan_Click`):** Saat tombol **Edit** pada baris tertentu ditekan, data mahasiswa dari baris tersebut dipindahkan kembali ke kontrol formulir input, indeks baris disimpan pada variabel `editingIndex`, dan label tombol simpan berubah menjadi *"Update Data"* untuk memperbarui data pada indeks terkait.
* **Delete (`BtnItemDelete_Click`):** Menampilkan kotak dialog konfirmasi (`Yes/No`) saat tombol **Hapus** ditekan untuk mencegah penghapusan data secara tidak sengaja sebelum menghapus entri dari daftar.
* **Reset (`ClearForm`):** Mengosongkan seluruh kolom input, mengembalikan pilihan `ComboBox` dan `RadioButton` ke kondisi awal, serta mereset status tombol kembali ke mode tambah data baru.
