Menu keluarga di gunakan untuk menampilkan No KK, nama kepala keluarga, Rt, Rw dan lain sebagainya. Untuk mengakses data keluarga silakan buka kependudukan pada main menu kemudian pilih keluarga, halaman data keluarga akan di tampilkan seperti pada gambar di bawah:

![tampil keluarga](https://user-images.githubusercontent.com/5483330/131109833-624d6cbb-bf38-492f-adbf-a4e5126f612e.jpg)


## Import Data Keluarga

Untuk import data keluarga  silakan pilih tombol import seperti gambar di bawah

![import keluarga](https://user-images.githubusercontent.com/5483330/131110485-e9624140-71b7-48a6-8585-1b640dcc02e4.jpg)

setelah itu akan akan muncul halaman import keluarga , silakan telusuri dan pilih data yang akan di import, kemudian pilih tombol import. Seperti gambar di bawah ini:

![form impor keluargat](https://user-images.githubusercontent.com/5483330/131110845-ebd94fa3-628d-426c-b4aa-c59bb6a38999.jpg)

### Catatan

jika data sudah selesai di import, tapi data Keluarga tidak ada perubahan atau penambahan, gunakan perintah berikut :

```
php artisan queue:listen
``` 


Setelah proses impor data berhasil dan sinkronisasi data selesai, data penduduk adan ditampilkan pada tabel seperti berikut:

![Screenshot_11](https://user-images.githubusercontent.com/10582583/217152124-7db549c6-1f50-41a1-8b0b-b0abce8c6870.png)


sumber : https://github.com/OpenSID/OpenDK/wiki/Tanya-Jawab#tanya-kenapa-setiap-melakukan-impor-atau-sinkronisasi-data-tsb-tidak-masuk-ke-database


## Melihat Detail keluarga

Untuk melihat salah satu detail keluarga, klik pada ikon mata warna kuning seperti berikut:

![Screenshot_9](https://user-images.githubusercontent.com/10582583/217152304-8c9e22b7-16b4-442b-9508-cf2cb9321168.png)

Kemudian anda akan dibawa ke halaman detail keluarga, seperti berikut:

![Screenshot_10](https://user-images.githubusercontent.com/10582583/217152453-9625f751-abb8-4642-b45a-a95a43ecf3cb.png)
