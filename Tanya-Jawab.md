## Tanya: Kenapa muncul error saat mengakses aplikasi OpenDK padahal proses instalasi berhasil???

![error](https://user-images.githubusercontent.com/57283157/100545878-c6fbc400-3290-11eb-8037-5a0633d70386.JPG)

**Solusi:** <br/>
Kesalahan terjadi karena : 
1. `KD_DEFAULT_PROFIL` pd file `.env` tdk di isi dengan benar. OpenDK menggunakan kode kecamatan berdasarkan Permendagri 137 Tahun 2017, dan cara penulisannya adalah memisahkan setiap 2 digit dengan titik (.), contoh 73.71.02

![kode_wilayah](https://user-images.githubusercontent.com/57283157/100545982-543f1880-3291-11eb-8ec2-d643fe09af06.JPG)

2. `KD_DEFAULT_PROFIL` tidak tersedia/kosong pd table ref_wilayah. Ini bisa terjadi apabila proses instalasi tdk menjalankan perintah `php artisan db:seed`(berfungsi untuk memasukkan data awal)
![ref_wilayah](https://user-images.githubusercontent.com/57283157/100546747-936f6880-3295-11eb-8b22-827f27f1b330.JPG)
<br />

## Tanya: Saat install awal v21.10.01 atau dibawahnya, saat menjalankan perintah `php artisan db:seed` terjadi error???

![error](https://user-images.githubusercontent.com/57283157/137572712-ff5d746c-e2aa-4c26-82d4-f9a0c5aeeb0a.png)

**Solusi:** <br/>
Jalankan ulang perintah berikut : 
```
composer update
php artisan db:seed
```

## Tanya: Kenapa setiap melakukan impor atau sinkronisasi data tsb tidak masuk ke database???
**Solusi:** <br/>
Setelah melakukan impor atau sinkronisasi jalankan perintah berikut : 
```
php artisan queue:lsiten
``` 