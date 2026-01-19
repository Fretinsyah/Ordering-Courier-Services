Nama: Fretinsyah Ester Manik (JDW-B) 2025
README - Aplikasi Pemesanan Jasa Kurir Online

1.	Deskripsi Aplikasi
Aplikasi Pemesanan Kurir Online Adalah system berbasis web sederhana yang dibuat menggunakan PHP dan Bootstrap.
Pengguna dapat memesan layanan kurir, menghitung biaya pengiriman secara otomatis berdasarkan jenis layanan dan jarak tempuh, serta menyimpan hasil pemesanan ke file data.json.
Aplikasi ini disusun sebagai Latihan pemrograman web dasar menggunakan konsep:
•	Array
•	Fungsi
•	Percabangan (Switch)
•	File handling (JSON)
•	Form input dan output

2.	Tujuan Aplikasi
1. Melatih penggunaan PHP dasar untuk membangun aplikasi dinamis.
2. Menerapkan konsep array, fungsi, dan percabangan dalam kasus nyata.
3. Menghubungkan form HTML dengan proses PHP
4. Menyimpan data dalam format JSON tanpa menggunakan databaseMySQL
5. Menerapkan tampilan sederhana menggunakan Bootstrap CSS.

3.	Cara Penggunaan
1.	Buka aplikasi XAMPP
2.	Jalankan Apache melalu XAMPP Control panel.
3.	Salin folder proyek (latihansoal) kedalam direktori:
c:\xampp\htdocs\
4.	Buka browser dan ketik:
http://localhost/latihansoal/
5.	Isi Form:
•	Nama
•	Nomor HP
•	Jenis Layanan
•	Jarak Pengiriman
6.	Klik tombol Hitung untuk menampilkan hasil total biaya.
7.	Data pesanan akan tersimpan otomatis ke file data/data.json.




4.	Struktur Folder Proyek








5.	Tabel Biaya Layanan

Jenis Layanan	Biaya Dasar	Biaya per KM
Reguler	Rp 8.000	Rp 3.000
Ekspres	Rp 10.000 	Rp 4.000
Same Day	Rp 15.000	Rp 5.000
Instant	Rp 20.000	Rp 7.000
Drone Delivery	Rp 30.000	Rp 10.000

6.	Contoh Pengujian

Pengujian	Nama	Jenis Layanan 	Jarak	Biaya per KM
1	(Bebas)	Ekspres	10 km	Rp 10.000 + (10 × Rp 4.000) 
= Rp 50.000
2	(Bebas) 	Brone Delivery	3 km	Rp 30.000 + (3 × Rp 10.000) 
= Rp 60.000


7.	Teknologi yang Digunakan
- PHP +8
- HTML5
- Bootstrap CSS
- JSON
- XAMPP


