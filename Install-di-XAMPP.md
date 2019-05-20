## Berikut ini langkah-langkah Instalasi Aplikasi OpenDK di PC/Laptop (Lokal)

Pada panduan di bawah ini, kita asumsikan sudah terbiasa dengan PHP menggunakan XAMPP di Windows, akan tetapi belum berkenalan dengan Composer dan Laravel.

## Persiapan :
1. Memiliki CLI/Command Line Interface berupa Command Prompt (CMD) atau Power Shell (Terminal).
2. Memiliki Web Server (misal XAMPP) dengan PHP minimal versi 5.6. (disarankan versi 7.xx)
3. Apabila **Composer** belum terinstall, donwload terlebih dulu di https://getcomposer.org/download/, yang dilanjutkan dengan menjalankan aplikasi composer hasil download tadi sampai **Composer** terpasang. 
Jalankan `composer -v` melalui command prompt/terminal, untuk melakukan pengecekan apakah **Composer** sudah terpasang.
4. _Memiliki koneksi internet_ (untuk proses installasi).

## Langkah berikutnya :
1. Download Source Code dari repository Github (https://github.com/opensid/opendk/) dalam bentuk file Zip.
2. Extract file zip (source code) ke dalam direktori htdocs pada XAMPP, misal htdocs/opendk.
3. Melalui terminal(command prompt), pindah direktori/folder direktori opendk (cd c:\xampp\htdocs\opendk).
4. Jalankan perintah composer install (Ini yang perlu koneksi internet).
5. Composer akan menginstall dependency paket dari source code tersebut hingga selesai.
6. Jalankan perintah php artisan, untuk menguji apakah perintah artisan Laravel bekerja.
7. Buat database baru (kosong) pada mysql (melalui phpmyadmin).
8. Gandakan file `.env.example`, lalu rename menjadi `.env`.
9. Dari command prompt/terminal, jalankan php artisan key:generate (untuk generate key).
10. Setting koneksi database di file .env (DB_HOST, DB_DATABASE, DB_USERNAME, DB_PASSWORD).
11. Edit File `DasDataUmumTableSeeder.PHP` yang berada di folder `/opendk/database/seeds`
12. Edit File `DasProfilTableSeeder.PHP` yang berada di folder `/opendk/database/seeds`
11. Jalan kan perintah php artisan migrate db:seed (berfungsi untuk memasukkan data ke dalam database).

Apabila semua langkah di atas dijalankan tanpa ada kendala, Aplikasi OpenDK (Dashboard Kecamatan) sudah siap untuk dijalankan dengan mengetikkan alamat `http://localhost/opendk` di Chrome atau Firefox.
