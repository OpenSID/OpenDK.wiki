Sinkronisasi Data Penduduk OpenSID dgn OpenDK melalui API

Proses sinkronisasi ini akan otomatis menambah atau mengubah atau menghapus data penduduk di OpenDK sesuai dengan setiap perubahan data di OpenSID sehingga data penduduk di OpenDK akan selalu up-to-date dan persisten dgn data OpenSID.
Sinkronisasi ini bisa dilakukan secara rutin/berkala sesuai waktu yg dijadwalkan misalnya 2x seminggu ataupun setiap hari.

**Persiapan (Dilakukan hanya di awal saja)**

1. Menu Pengaturan -> Aplikasi :

- Masukan alamat server OpenDK di kolom api_opendk_server
- Masukan email login server OpenDK di kolom api_opendk_user
- Masukan password login server OpenDK di kolom api_opendk_password
![sinkronisasi_datapenduduk](https://user-images.githubusercontent.com/39736008/103152503-38a92e00-47bb-11eb-872a-109ec366c0ec.png)

2. Menu Pengaturan -> Database -> Export Database :

- Klik tombol "Buat Key"
- Klik tombol "Salin Key ke Clipboard"
![sinkronisasi_datapenduduk2](https://user-images.githubusercontent.com/39736008/103152545-9d648880-47bb-11eb-8e23-d669a16ce0d9.png)

3. Menu Pengaturan -> Aplikasi :

- Tempatkan posisi kursor di kolom api_opendk_key, Klik mouse kanan, Pilih dan klik "Paste"

**Sinkronisasi database (Dilakukan rutin/berkala)**

Menu Pengaturan -> Database -> Export Database :
- Klik tombol "Sinkronkan Database"
- Tunggu sampai proses Sinkronisasi Database selesai. Proses ini bisa memakan waktu beberapa menit tergantung jumlah data penduduk
![sinkronisasi_datapenduduk3](https://user-images.githubusercontent.com/39736008/103152560-b66d3980-47bb-11eb-8c46-da49bdbf1ddb.png)

3. Di OpenDK
- Command queue listen untuk background sudah harus dijalankan.
Buka Terminal bagi pengguna Linux atau Mac OS dan CMD bagi pengguna Windows -> Masuk Ke Directory/Folder tempat OpenDK diletakkan -> ketik:
```terminal
php artisan queue:listen
```
[![Screen-Shot-2020-12-27-at-06-29-28.png](https://i.postimg.cc/3xPSKzpn/Screen-Shot-2020-12-27-at-06-29-28.png)](https://postimg.cc/FYVgpWTL)
