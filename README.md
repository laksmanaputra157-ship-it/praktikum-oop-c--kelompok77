# praktikum-oop-c--kelompok77
Program Inventaris Alat Laboratorium menggunakan C++ dan OOP

# Sistem Manajemen Inventaris Alat Laboratorium

Program ini dikembangkan untuk memenuhi tugas **Aktivitas Praktikum Pertemuan 8 (Bab 8.3: Object dan Class)** pada mata kuliah Dasar Pemrograman. Aplikasi berbasis konsol (C++) ini dirancang untuk membantu pengelolaan daftar dan stok alat praktikum laboratorium sekolah secara terstruktur dengan menerapkan konsep Pemrograman Berorientasi Objek (OOP), meliputi `class`, `object`, `constructor`, `encapsulation`, dan `method`[cite: 1, 85].

---

## 1. Deskripsi dan Tujuan Program

### Latar Belakang Persoalan
Pencatatan alat praktikum laboratorium sekolah (seperti mikroskop, tabung reaksi, dan multimeter) yang masih dilakukan secara manual sering menimbulkan berbagai kendala, seperti data alat yang duplikat atau tidak konsisten, kesulitan memeriksa stok alat yang tersedia, serta pencatatan penambahan stok yang tidak efisien[cite: 1, 85].

### Tujuan Program
Program ini dibangun sebagai modul inventaris sederhana untuk mengatasi persoalan tersebut dengan fitur utama[cite: 1, 85, 86]:
* Merepresentasikan entitas alat praktikum ke dalam `class AlatLaboratorium`[cite: 1, 85].
* Menyimpan data dasar setiap alat berupa `nama`, `kategori`, dan `jumlah` secara aman menggunakan prinsip enkapsulasi (`private`)[cite: 1, 79, 86].
* Mengelola koleksi beberapa objek alat secara dinamis menggunakan container `std::vector`[cite: 1, 86, 91].
* Menyediakan antarmuka menu interaktif untuk menampilkan daftar seluruh alat, menambah jumlah stok, dan mengurangi jumlah stok dengan validasi input.

---

## 2. Cara Menjalankan dan Cara Kerja Program

### Cara Menjalankan Program
1. Pastikan compiler **g++** sudah terpasang di komputer.
2. Buka terminal atau Command Prompt pada direktori utama proyek (`praktikum-oop-c--kelompok77`).
3. Kompilasi seluruh file sumber (`.cpp`) secara bersamaan menjadi satu file executable:
   ```bash
   g++ src/main.cpp src/AlatLaboratorium.cpp -o program

## Jalankan program hasil kompilasi :
- Linux / macOS :
./program

Windows (CMD / PowerShell):
program.exe

## Cara Kerja Porgram
1. Inisialisasi Data Awal: Saat dijalankan, fungsi main() membuat sebuah std::vector<AlatLaboratorium> bernama daftarAlat yang langsung diisi 5 objek awal melalui constructor (Mikroskop, Tabung Reaksi, Multimeter, Gelas Ukur, dan Termometer).

2. Perulangan Menu Interaktif: Program menggunakan struktur perulangan do-while untuk terus menampilkan 4 pilihan menu utama hingga pengguna memilih menu keluar (4).

3. Pemrosesan Menu (switch-case):

    Menu 1 (Tampilkan Daftar Alat): Melakukan iterasi pada seluruh elemen daftarAlat dan memanggil method tampilkanInfo() untuk mencetak tabel nama alat, kategori, dan jumlah stok terkini.

    Menu 2 (Tambah Jumlah Alat): Menampilkan daftar alat bernomor urut, meminta pengguna memilih nomor alat (indeks) dan jumlah penambahan, lalu memanggil tambahJumlah(n) yang memvalidasi agar nilai penambahan lebih besar dari 0.

    Menu 3 (Kurangi Jumlah Alat): Menampilkan daftar alat bernomor urut, meminta pengguna memilih nomor alat (indeks) dan jumlah pengurangan, lalu memanggil kurangiJumlah(n) yang memvalidasi agar nilai pengurangan lebih besar dari 0 dan tidak melebihi stok yang tersedia.

    Menu 4 (Keluar): Menampilkan pesan penutup dan menghentikan perulangan program.

## 3. Struktur Folder, Class, and Method
### Struktur Project
praktikum-oop-c--kelompok77/
├── docs/
│   ├── Class_Diagram-Class Diagram (Al[...]).png
│   ├── Flowchart (main.cpp).drawio.png
│   ├── Tampilan pertama saat program [...].png
│   ├── Tambahkan jumlah alat dan outp[...].png
│   ├── Fungsi kurangi jumlah alat dan ha[...].png
│   └── Sistem Keluar.png
├── src/
│   ├── AlatLaboratorium.hpp   # File header (deklarasi class, atribut, dan prototipe method)
│   ├── AlatLaboratorium.cpp   # File implementasi constructor dan seluruh method class
│   └── main.cpp               # Program utama (pengelolaan vector objek dan menu interaktif)
└── README.md                  # Dokumentasi lengkap proyek

## Penjelasan Class dan Method(AlatLaboratorium)
Seluruh data dan perilaku objek alat dibungkus di dalam class AlatLaboratorium dengan rincian berikut:

(Bagian), (Nama anggota), (Hak akses), (Keterangan)

Atribut, nama (std::string), private, Menyimpan nama alat laboratorium.

Atribut, kategori (std::string), private, "Menyimpan jenis/kategori alat (Optik, Gelas, Elektronik, Pengukur)."

Atribut, jumlah (int), private, Menyimpan jumlah stok alat yang tersedia saat ini.

Constructor, AlatLaboratorium(...),public, "Menginisialisasi nilai awal nama, kategori, dan jumlah (otomatis diset 0 jika input awal negatif)."

Getter,"getNama(), getKategori(), getJumlah()", public, Mengambil nilai atribut private secara aman dari luar class (enkapsulasi).

Method,tampilkanInfo(), public, "Menampilkan informasi nama, kategori, dan jumlah stok alat dalam format kolom yang rapi."

Method, tambahJumlah(int n), public, Menambahkan stok alat sebanyak n jika n > 0 dan menampilkan notifikasi status.

Method, kurangiJumlah(int n), public, Mengurangi stok alat sebanyak n apabila n > 0 dan n <= jumlah.

## 4. Penjelasan Diagram Rancangan (Class Diagram and Flowchart)
NB : Diagram Class dan Flowchart ada di folder docs

### Class Diagram (AlatLaboratorium.hp)
Class Diagram hanya mengambil struktur dari AlatLaboratorium.hpp: Karena class diagram berfungsi menggambarkan cetak biru (blueprint) dari suatu class (apa saja atribut dan method yang dimiliki, serta hak akses private/public-nya). Di proyek ini, seluruh rancangan class berada di AlatLaboratorium.hpp.

### Flowchart (main.cpp)
main.cpp dibuat flowchart karena main.cpp adalah titik awal eksekusi program (input menu dari user -> pemrosesan -> output)

### Bagaimana dengan AlatLaboratorium.cpp?
File .cpp berisi detail implementasi (isi kode) dari fungsi-fungsi yang sudah tercantum di AlatLaboratorium.hpp. Di dalam class diagram, method seperti tambahJumlah(int n) dan kurangiJumlah(int n) sudah terwakili namanya di kotak bagian bawah class. Jadi, tidak perlu dibuatkan class diagram terpisah lagi.

## Hasil Pengujian Program (Screenshoot Result)
NB : Screenshot bisa dilihat di folder docs, disini berisi penjelasannya

### A. Tampilan Awal & Daftar Alat (Menu 1)
Saat program pertama kali dijalankan, menu utama akan muncul. Ketika pengguna memilih opsi 1, sistem menampilkan tabel seluruh alat laboratorium beserta kategori dan jumlah stok awalnya.

### B. Tambah Jumlah Alat (Menu 2)
Ketika pengguna memilih opsi 2, sistem menampilkan daftar alat bernomor urut, meminta nomor alat serta jumlah penambahan stok, lalu menampilkan notifikasi [BERHASIL] beserta total stok terbaru.

### C. Kurangi Jumlah Alat (Menu 3)
Ketika pengguna memilih opsi 3, sistem meminta nomor alat dan jumlah pengurangan stok. Sistem memvalidasi agar pengurangan tidak melebihi stok yang tersedia sebelum memperbarui jumlah sisa stok.

### D. Keluar dari Program (Menu 4)
Ketika pengguna memilih opsi 4, perulangan menu utama berhenti dan program menampilkan pesan penutup sebelum selesai dijalankan.