## Berikut ini langkah-langkah Instalasi Aplikasi OpenDK di PC/Laptop (Lokal)

Pada panduan di bawah ini, kita asumsikan sudah terbiasa dengan PHP menggunakan XAMPP di Windows, akan tetapi belum berkenalan dengan Composer dan Laravel.

## Persiapan :
1. Memiliki CLI/Command Line Interface berupa Command Prompt (CMD) atau Power Shell (Terminal).
2. Memiliki Web Server (misal XAMPP) dengan PHP minimal versi 5.6. (disarankan versi 7.xx)
3. Apabila **Composer** belum terinstall, donwload terlebih dulu di https://getcomposer.org/download/, yang dilanjutkan dengan menjalankan aplikasi composer hasil download tadi sampai **Composer** terpasang. 
Jalankan `composer -v` melalui command prompt/terminal, untuk melakukan pengecekan apakah **Composer** sudah terpasang.
<img src=https://user-images.githubusercontent.com/45786885/58004975-bfd9ee80-7b0e-11e9-8ad5-6328e75f30d3.png width=70%>
<br /><br />
4. Memiliki koneksi internet (untuk proses installasi).

## Langkah berikutnya :
1. Download Source Code dari repository Github (https://github.com/opensid/opendk/) dalam bentuk file Zip.
2. Extract file zip (source code) ke dalam direktori htdocs pada XAMPP, misal htdocs/opendk.
<img src=https://user-images.githubusercontent.com/45786885/58004766-2ad6f580-7b0e-11e9-8268-7cb34a4a732b.png width=80%><br /><br />
3. Melalui terminal(command prompt), pindah direktori/folder direktori opendk (cd c:\xampp\htdocs\opendk).
4. Jalankan perintah `composer install` (Ini yang perlu koneksi internet).
5. Composer akan menginstall dependency paket dari source code tersebut hingga selesai.
6. Jalankan perintah php artisan, untuk menguji apakah perintah `artisan` Laravel bekerja.
<img src=https://user-images.githubusercontent.com/45786885/58005071-07f91100-7b0f-11e9-9754-ca0cf2c29f02.png width=80%>
<br /><br />

7. Buat database baru (kosong) pada mysql (melalui phpmyadmin).
8. Gandakan file `.env.example`, lalu rename menjadi `.env`.
9. Dari command prompt/terminal, jalankan `php artisan key:generate` (untuk generate key).
10. Setting koneksi database di file `.env` (DB_HOST, DB_DATABASE, DB_USERNAME, DB_PASSWORD).
<img src=https://user-images.githubusercontent.com/45786885/58005277-78a02d80-7b0f-11e9-932b-4ac441fed733.png width=80%>
<br /><br />

11. Edit File `DasDataUmumTableSeeder.PHP` yang berada di folder `/opendk/database/seeds`
<img src=https://user-images.githubusercontent.com/45786885/58005504-f6fccf80-7b0f-11e9-92db-6e4f8d225fee.png width=80%>
<br /><br />

12. Edit File `DasProfilTableSeeder.PHP` yang berada di folder `/opendk/database/seeds`
<img src=https://user-images.githubusercontent.com/45786885/58005554-1ac01580-7b10-11e9-93af-a73fc8c1f6fc.png width=80%>
<br /><br />

11. Jalan kan perintah `php artisan migrate db:seed` (berfungsi untuk memasukkan data ke dalam database).
<img src=https://user-images.githubusercontent.com/45786885/58005610-3a573e00-7b10-11e9-9af5-9b9c179de585.png width=80%>
<br /><br />

Apabila semua langkah di atas dijalankan tanpa ada kendala, Aplikasi OpenDK (Dashboard Kecamatan) sudah siap untuk digunakan dengan mengetikkan alamat `http://localhost/opendk` di Chrome atau Firefox.
