Seperti kita ketahui password untuk user _super admin_ adalah text/string `password` dan ini berlaku standard instalasi dari awal. Bagaimana kalau kita ingin menggantinya ? caranya ada 2 (dua), yakni dengan mengganti/edit file **UsersTableSeeder.php** yang berada di dalam folder `database/seed`, dan mengganti baris 39 yang berisi variable 'password' yang di isi dengan kata > password <, gantilah dengan password yang diinginkan.

Cara penggantian ini bisa dilakukan bersamaan dengan proses instalasi awal (bersama dengan file-file seed lain yang di edit) atau saat instalasi telah selesai. Khusus untuk cara kedua, yakni setelah instalasi selesai, kita perlu melakukan langkah tambahan setelah edit file dimaksud, yaitu dengan menjalankan perintah : 

**`php artisan db:seed --class=UserstableSeeder`**

![](https://user-images.githubusercontent.com/45786885/79880153-d1600080-8419-11ea-9af9-6fe3e02366d9.png)

perintah di atas dijalankan melalui `cli/terminal/command prompt` jika di lokal, sedangkan kalau di cPanel kita perlu melakukannya melalui fitur TERMINAL, atau juga melalui akses SSH dengan bantuan aplikasi PUTTY

Oleh karena itu Hosting OpenDK sebaiknya menggunakan jasa Hosting yang menyediakan fitur TERMINAL untuk mempermudah langkah-langkah lanjutan dalam proses instalasi OpenDK atau Pemeliharaan OpenDK

