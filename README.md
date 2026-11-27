Judul: Broken Access Control - Bisa memilih/membeli nilai matkul yang tidak diampu

Deskripsi:
Saat menjelajahi fitur reward/quest di web bLecturer, saya menemukan bahwa 
saya bisa memilih/menukar nilai untuk matkul "Keamanan Siber", padahal saya 
hanya mengampu matkul "Pemrograman Berbasis Web" dan "Dasar-Dasar Keamanan 
Informasi". Sistem ini tersinkron otomatis dengan akun UNEJ, sehingga 
berpotensi mengubah nilai akademik resmi untuk matkul yang tidak saya ambil.

1. Login ke https://diksy.ilkom.unej.ac.id menggunakan akun UNEJ
2. Buka halaman "Marketplace"
3. Pada daftar matkul yang tersedia untuk ditukar nilai, matkul "Keamanan Siber" 
   ikut muncul sebagai pilihan, padahal saya tidak terdaftar/mengampu matkul 
   tersebut.

Dampak:
Pengguna berpotensi mendapatkan/mengubah nilai matkul yang bukan haknya, 
yang bisa disalahgunakan untuk manipulasi nilai akademik.

Saran:
Perlu validasi server-side untuk memastikan matkul yang bisa dipilih/ditukar 
sesuai dengan matkul yang benar-benar diampu mahasiswa tersebut (cek enrollment 
sebelum transaksi diproses).

Lampiran: ![Bukti screenshot](images/20261127133125.png)
