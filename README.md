Judul: Broken Access Control - Bisa memilih/membeli nilai matkul yang tidak diampu

Deskripsi:
Waktu saya mau lihat harga2 di marketplace, saya menemukan nilai untuk matkul
"Keamanan Siber", padahal saya tidak menempuh matkul tersebut.
Jadi menurut saya ini berpotensi mengubah nilai akademik
resmi untuk matkul yang tidak saya ambil (takutnya kepencet gitu pak).

1. Login ke https://diksy.ilkom.unej.ac.id menggunakan akun UNEJ
2. Buka halaman "Marketplace"
3. Pada daftar matkul yang tersedia untuk ditukar nilai, matkul "Keamanan Siber" 
   ikut muncul sebagai pilihan, padahal saya tidak menempuh matkul 
   tersebut.

Dampak:
Pengguna berpotensi mendapatkan/mengubah nilai matkul yang bukan haknya, 
yang bisa disalahgunakan untuk manipulasi nilai akademik.

Saran:
Perlu validasi server-side untuk memastikan matkul yang bisa dipilih/ditukar 
sesuai dengan matkul yang benar-benar diampu mahasiswa tersebut (cek enrollment 
sebelum transaksi diproses).

Lampiran: ![Bukti screenshot](images/20261127133125.png)
