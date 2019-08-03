## Berikut ini langkah-langkah Instalasi Aplikasi OpenDK di PC/Laptop (Lokal)

Pada panduan di bawah ini, kita asumsikan sudah terbiasa dengan PHP menggunakan XAMPP di Windows, akan tetapi belum berkenalan dengan Composer dan Laravel.

## Persiapan :
1. Memiliki _CLI/Command Line Interface_ berupa _Command Prompt (CMD)_ atau _Power Shell (Terminal)_.
2. Memiliki Web Server (XAMPP/WAMPP/LARAGON) dengan PHP minimal versi 7.00 dan maksimal versi 7.2
3. Apabila **Composer** belum terinstall, donwload terlebih dulu di https://getcomposer.org/download/, yang dilanjutkan dengan menjalankan aplikasi composer hasil download tadi sampai **Composer** terpasang. 
Jalankan `composer -v` melalui command prompt/terminal, untuk melakukan pengecekan apakah **Composer** sudah terpasang.
<img src=https://user-images.githubusercontent.com/45786885/58004975-bfd9ee80-7b0e-11e9-8ad5-6328e75f30d3.png width=70%>
<br /><br />
4. Memiliki koneksi internet (untuk proses installasi). <br />
5. Jalankan XAMPP/WAMPP/LARAGON dengan hak sebagai Administrator atau lebih dikenal dengan `Run As Administrator`
<br />

## Langkah berikutnya :
1. Download Source Code dari repository Github (https://github.com/opensid/opendk/) dalam bentuk file Zip.
2. Extract file zip (source code) ke dalam direktori htdocs pada XAMPP, misal : **htdocs/opendk**.
<img src=https://user-images.githubusercontent.com/45786885/58004766-2ad6f580-7b0e-11e9-8268-7cb34a4a732b.png width=80%><br /><br />
3. Melalui _terminal(command prompt)_, pindah direktori/folder **`opendk`** (cd c:\xampp\htdocs\opendk).
4. Jalankan perintah `composer install` (Ini yang perlu koneksi internet).
5. Composer akan menginstall _**dependency packet**_ dari _**source code OpenDK**_ tersebut hingga selesai.
6. Jalankan perintah `php artisan` dari _command prompt/terminal_, untuk menguji apakah perintah `artisan` Laravel bekerja.
<img src=https://user-images.githubusercontent.com/45786885/58005071-07f91100-7b0f-11e9-9754-ca0cf2c29f02.png width=80%>
<br /><br />

7. Buat database baru (kosong) pada mysql (melalui phpmyadmin).
8. Gandakan file `.env.example`, lalu rename menjadi `.env`
<img src=https://user-images.githubusercontent.com/45786885/58600673-c820ef00-82af-11e9-930a-3df53ad2d339.png width=80%>
<br /><br />

9. Dari _command prompt/terminal_, jalankan `php artisan key:generate` (untuk generate key).
<img src=https://user-images.githubusercontent.com/45786885/58600799-34035780-82b0-11e9-9801-8d8ac3c1479a.png width=80%>
<br /><br />

10. Setting koneksi database di file `.env` (DB_HOST, DB_DATABASE, DB_USERNAME, DB_PASSWORD). Bisa menggunakan Notepad atau Notepad++ untuk editor nya.
<img src=https://user-images.githubusercontent.com/45786885/58601946-243a4200-82b5-11e9-9afa-345fc1558234.png width=80%>
<br />
Perhatian : Untuk versi terbaru dari OpenDK, sudah menggunakan kode kecamatan berdasarkan Permendagri 137 Tahun 2017, dan cara penulisannya adalah memisahkan setiap 2 digit dengan titik (.), contoh 14.04.56
<br /><br />

11. Edit File `DasDataUmumTableSeeder.PHP` yang berada di folder `/opendk/database/seeds`
<img src=https://user-images.githubusercontent.com/45786885/58005504-f6fccf80-7b0f-11e9-92db-6e4f8d225fee.png width=80%>
<br />
Perhatian : Untuk versi terbaru dari OpenDK, sudah menggunakan kode kecamatan dan atau desa berdasarkan Permendagri 137 Tahun 2017, dan cara penulisannya adalah memisahkan setiap 2 digit dengan titik (.), contoh 14.04.56
<br /><br />

12. Edit File `DasProfilTableSeeder.PHP` yang berada di folder `/opendk/database/seeds`
<img src=https://user-images.githubusercontent.com/45786885/58005554-1ac01580-7b10-11e9-93af-a73fc8c1f6fc.png width=80%>
<br />
Perhatian : Untuk versi terbaru dari OpenDK, sudah menggunakan kode kecamatan dan atau desa berdasarkan Permendagri 137 Tahun 2017, dan cara penulisannya adalah memisahkan setiap 2 digit dengan titik (.), contoh 14.04.56
<br /><br />

11. Jalan kan perintah `php artisan migrate` dari _command prompt/terminal_. (berfungsi untuk membuat tabel ke dalam database).
<img src=https://user-images.githubusercontent.com/45786885/58601266-526a5280-82b2-11e9-9f52-b559474a99b9.png width=80%>
<br /><br />

12. Dilanjutkan dengan perintah 'php artisan db:seed' (berfungsi untuk memasukkan data awal ke dalam tabel-tabel yang telah tercipta sebelumnya melalui langkah nomor 11)
<img src=https://user-images.githubusercontent.com/45786885/58601314-6dd55d80-82b2-11e9-97a5-f523241a8cd9.png width=80%>
<br /><br />

Apabila semua langkah di atas dijalankan tanpa ada kendala, Aplikasi OpenDK (Dashboard Kecamatan) sudah siap untuk digunakan dengan mengetikkan alamat `http://localhost/opendk` di Chrome atau Firefox.
Langkah berikutnya adalah, jika keluar seperti gambar di bawah ini :
<img src=https://user-images.githubusercontent.com/249563/57964574-744b0780-798b-11e9-964f-8667472c8636.jpg width=80%>
<br /><br />
dilanjutkan dengan mengikuti wizard (langkah-langkah) : 
<img src=https://user-images.githubusercontent.com/45786885/58609388-97ea4800-82d1-11e9-9d1f-a608852f559a.png width=80%>
<br /><br />
<img src=https://user-images.githubusercontent.com/45786885/58609564-23fc6f80-82d2-11e9-82d8-16b414587aa6.png width=80%>
<br /><br />
<img src=https://user-images.githubusercontent.com/45786885/58609670-a71dc580-82d2-11e9-80eb-a65beafb5e24.png width=80%>
<br /><br />
<img src=https://user-images.githubusercontent.com/45786885/58609754-f3690580-82d2-11e9-9235-bb9f888aac89.png width=80%>
<br /><br />
<img src=https://user-images.githubusercontent.com/249563/57964577-74e39e00-798b-11e9-93e2-9e589ed3c0d0.jpg width=80%>
<br /><br />

Jika ada pesan kesalahan : `whoops looks like something went wrong` di browser, abaikan saja.
Selanjutnya, buka aplikasi OpenDK dengan alamat : `http://localhost/opendk` dari browser.
<img src=https://user-images.githubusercontent.com/45786885/58609956-da148900-82d3-11e9-98c5-cb58cce62442.png width=80%>
<br /><br />

Untuk masuk sebagai Administrator, bisa login menggunakan : 
- Username : admin@mail.com
- Password : password