Sinkronisasi Data Penduduk OpenSID dgn OpenDK melalui API

Proses sinkronisasi ini akan otomatis menambah atau mengubah atau menghapus data penduduk di OpenDK sesuai dengan setiap perubahan data di OpenSID sehingga data penduduk di OpenDK akan selalu up-to-date dan persisten dgn data OpenSID.
Sinkronisasi ini bisa dilakukan secara rutin/berkala sesuai waktu yg dijadwalkan misalnya 2x seminggu ataupun setiap hari.

**Persiapan (Dilakukan hanya di awal saja)**
1. Buka Aplikasi OpenDK : 
   - Klik menu Pengaturan > Pengguna
   - Buat user baru dengan role Admin-desa
     ![image](https://user-images.githubusercontent.com/20056421/172665013-8c82fddd-333a-4dde-b1f0-25559b0c6474.png)
   - Klik simpan jika sudah selesai. Harap catat email dan passwordnya karena akan digunakan untuk melakukan pengaturan di OpenSID.

2. Buka Aplikasi OpenSid :
   - masuk ke menu **opendk > sinkronisasi**   
     ![image](https://user-images.githubusercontent.com/20056421/172665578-9da4d976-8683-458e-a2ba-2a3682033f71.png)
   - pilih tab **buat key**
     ![image](https://user-images.githubusercontent.com/20056421/172666185-a4db2c90-f9fd-4d0a-8e06-627ec2cf8127.png)
   - masukkan alamat aplikasi Opendk, email di opendk, dan password di opendk.
   - klik buat key untuk meng-_generate _ key.
   - jika benar, form **Api Opendk Key** akan terisi otomatis. jika salah akan muncul notifikasi 
   - klik **Simpan Pengaturan** jika sudah selesai.
   
    ![image](https://user-images.githubusercontent.com/20056421/172666570-9602897a-c25c-46fc-9a26-0b71e0fa4c78.png)

    ![image](https://user-images.githubusercontent.com/20056421/172666386-7a593f97-e722-4728-9cec-db8bc2b988b0.png)
     notifikasi jika user yang dimasukkan salah
 
**Melakukan Sinkronisasi**
1. Buka Aplikasi OpenSid :
   - Masuk ke menu **opendk > sinkronisasi**   
   - pilih tab **OPENDK**
   - klik kirim Data
   ![image](https://user-images.githubusercontent.com/20056421/172667408-10299fac-6a26-40e5-904e-2a03d50e7f3d.png)

2. Di OpenDK
- Command queue listen untuk background sudah harus dijalankan.
Buka Terminal bagi pengguna Linux atau Mac OS dan CMD bagi pengguna Windows -> Masuk Ke Directory/Folder tempat OpenDK diletakkan -> ketik:
```terminal
php artisan queue:listen
```
[![Screen-Shot-2020-12-27-at-06-29-28.png](https://i.postimg.cc/3xPSKzpn/Screen-Shot-2020-12-27-at-06-29-28.png)](https://postimg.cc/FYVgpWTL)
