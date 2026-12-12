# Robot Otomasi Digital AI

Aplikasi otomatisasi cerdas berbasis teknologi AI yang dirancang untuk mempermudah dan mempercepat pengelolaan produk digital di berbagai platform yang didukung.

Melalui eksekusi file `Robot.exe`, sistem menjalankan tugas-tugas rutin secara otomatis, cepat, dan presisi tanpa perlu proses manual.

## 🚀 Fungsi Utama Aplikasi

Daftar modul otomatisasi yang tersedia berdasarkan platform layanan yang didukung:

### DigiFlazz (Buyer)
1. **Perbaiki Produk Gangguan**  
   Mencari dan mengganti *seller/supplier* pada produk yang mengalami gangguan dengan alternatif cadangan yang lebih stabil.
2. **Tambah Produk Baru**  
   Melakukan pemindaian (*scanning*) pada zona atau kategori tertentu untuk menambahkan daftar produk baru secara otomatis.
3. **Perbaiki Produk Spesifik**  
   Menjalankan proses perbaikan khusus pada produk target berdasarkan daftar yang Anda tentukan.
4. **Perbaiki Kode Produk**  
   Menyelaraskan dan merapikan penamaan kode produk secara massal.
5. **Perbaiki Status Produk**  
   Mengecek dan memperbarui status produk (dari OFF menjadi ON) secara otomatis setelah gangguan selesai.
5. **Pengaturan Robot**
   Konfigurasi parameter kerja robot dapat disesuaikan langsung melalui menu **Pengaturan Robot** di terminal:
   - Mengubah batas maksimal produk yang diproses.
   - Menentukan daftar *seller/supplier* prioritas.
   - Menentukan daftar *seller/supplier* yang dihindari.
   - Menambah atau menghapus target nama produk spesifik.

### Prodeskel (Profil Desa & Kelurahan)
1. **Tambah Data**  
   Mengambil data penduduk dari Google Spreadsheet lalu mengisi formulir DDK Kontinyu di situs Prodeskel secara otomatis — mulai dari pencarian KK, pengisian data Anggota Keluarga (AK), hingga penyimpanan. Dilengkapi sistem *checkpoint* agar bisa dilanjutkan jika terhenti.
2. **Hapus Data**  
   Membaca daftar Kode Keluarga dari tab *Penghapusan* di Spreadsheet, lalu mencari dan menghapus data KK tersebut satu per satu dari sistem Prodeskel secara otomatis.
3. **Salin Spreadsheet Master (Setup)**  
   Membuka tautan *template* Spreadsheet resmi yang sudah dilengkapi *Apps Script* bawaan. Pengguna cukup menyalin (*Make a Copy*), menjalankan otorisasi satu kali, dan Spreadsheet siap digunakan sebagai sumber data robot.

   > **Catatan Otorisasi:** Saat menjalankan Apps Script untuk pertama kali, Google akan menampilkan peringatan *"Google belum memverifikasi aplikasi ini"*. Ini adalah hal yang **normal dan aman** — script tersebut hanya menjembatani koneksi antar-file di dalam Akun Google Anda sendiri. Klik *Lanjutan (Advanced)* → *Buka Program Prodeskel (tidak aman)* → *Izinkan (Allow)*.

### SIKS-NG (Kemensos RI)
1. **Penyalinan Data Massal ke Excel**  
   Mengekstrak data penerima bantuan dan data keluarga dari situs SIKS-NG Kemensos RI (Data BNBA DTSEN, Data DTKS, maupun URL kustom) langsung ke dalam file Excel (`.xlsx`), termasuk detail Desil Nasional, Potensi Desil, Program Bansos Aktif, dan Daftar Anggota Keluarga secara hierarkis.
2. **Pengisian Formulir Otomatis Multi-Sumber (Wizard DTSEN BPS)**  
   Mengisi formulir SIKS-NG / DTSEN BPS secara bertahap dengan AI Vision + DOM Inspector dari Excel/CSV, Google Spreadsheet, Portal Web Lokal, maupun Tab Browser lain (termasuk konfirmasi wilayah via modal dan unduh/upload foto on-demand).
3. **Pengurai Kartu Keluarga & Preservasi Nomor Identitas**  
   Memecah tampilan kartu vertikal secara otomatis, membuka sensor (`***`) via hover cursor, dan menjaga nomor berdigit panjang (Nomor KK dan NIK $\ge$ 10 digit) tetap sebagai teks murni di Excel agar terhindar dari notasi ilmiah (`1.81001E+15`).
4. **Analisis AI Terintegrasi (Google Gemini AI + Rotasi Multi-Token)**  
   Dilengkapi rotasi token otomatis bila kuota habis, *instant template fallback*, serta navigasi pagination Semi-Otomatis & Otomatis Penuh yang aman terhadap gangguan CAPTCHA.

### Auto Jawab AI (Pilihan Ganda & Esai)
1. **Pemantau Halaman Otomatis Tanpa Perintah Tambahan**  
   Cukup masukkan API Key Gemini AI (mendukung rotasi multi-token) dan URL halaman target. Sistem membuka Chrome persisten dan terus memantau perpindahan menu/tab/halaman maupun tombol *Selanjutnya* secara otomatis.
2. **Hemat Kuota (Zero-Call saat Kosong)**  
   Jika halaman aktif tidak memiliki pertanyaan (misalnya dashboard, menu navigasi, kotak pencarian, atau *invisible reCAPTCHA*), sistem hanya memantau tanpa memanggil API AI.
3. **Deteksi Multi-Format & Klik Cerdas 3 Metode**  
   Mendukung pilihan ganda (`radio` & `checkbox`), pilihan tombol/kartu non-checkbox (`choice_custom`), dropdown (`<select>`), serta isian esai (`textarea` / `contenteditable` / input teks), termasuk `iframe` *same-origin*. Untuk opsi pilihan, sistem memverifikasi apakah pilihan benar-benar tampil terpilih dan otomatis mencoba hingga 3 metode (DOM click, klik mouse fisik, dan klik pembungkus + keyboard).
4. **Notifikasi Fallback di Pojok Kanan Bawah Browser**  
   Saat semua metode klik otomatis berhasil, sistem bekerja senyap tanpa notifikasi tambahan. Hanya jika semua metode klik gagal menandai opsi, notifikasi saran muncul di pojok kanan bawah browser agar Anda tinggal mengklik manual dan sistem otomatis melanjutkan ke soal berikutnya.

### Asisten Agent (Otomasi AI Multi-Fungsi Bebas)
1. **Cukup Token + Instruksi Bebas**  
   Masukkan API Key Gemini AI (mendukung rotasi multi-token) dan instruksi bahasa Indonesia apa saja — agen akan menentukan langkah dan mengerjakannya secara otonom.
2. **Otomasi Web & Browser Universal**  
   Buka URL apa saja, isi formulir (dari Excel/CSV, Google Sheet, Tab Browser lain, atau Portal Paste lokal), tangani modal/popup, multi-tab, upload/download file, serta salin tabel/kartu halaman web ke Excel.
3. **Pengolah Dokumen Excel (`.xlsx`/`.csv`) & Word (`.docx`)**  
   Mengolah file Excel (filter, urutkan, rekap `SUM`/`COUNT`, gabung tabel, rumus Excel, multi-sheet), membuat dokumen laporan Word terstruktur (heading, daftar, tabel biru navy), maupun pengisian massal template Word (`{{KOLOM}}` / `[KOLOM]`).
4. **Pengambil Bahan Multi-Sumber**  
   Dapat memakai bahan dari banyak sumber sekaligus: URL web, Google Spreadsheet, Excel, CSV, Word (`.docx`), PDF (`.pdf`), teks/JSON, maupun halaman browser Chrome yang sedang dibuka.

<!-- Tambahkan platform baru di bawah ini sesuai ketersediaan layanan -->

## ⚙️ Cara Penggunaan

1. **Pengguna / Pembeli:** Jalankan file **`Robot.exe`**.
2. Ketik angka pada menu terminal untuk memilih platform layanan dan tugas yang ingin dijalankan.
3. Robot akan bekerja secara otomatis hingga proses selesai. Seluruh data hasil *output* akan tersimpan di dalam folder `Data_...` yang sesuai di samping file robot.

## 🤖 Teknologi AI & Kontribusi

Proyek ini memanfaatkan teknologi AI untuk mengoptimalkan otomatisasi tugas dan alur navigasi sistem. Seiring dengan terus bertambahnya dukungan integrasi platform layanan di masa depan, **bantuan kontribusi dari pengguna dan pengembang sangat dibutuhkan**.

Jika Anda menggunakan proyek ini dan ingin membantu pengembangannya (seperti menambahkan modul layanan baru, perbaikan bug, atau optimalisasi logika AI), Anda sangat diundang untuk berkontribusi melalui *pull request* atau menyampaikan ide di bagian *issues*.
