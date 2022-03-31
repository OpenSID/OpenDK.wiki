Pada menu penduduk di gunakan untuk menampilkan data penduduk seperti nama, nik, no kk, umur, pekerjaan dan lain sebagainya. Untuk mengakses data penduduk silakan pilih kependudukan dan klik penduduk, maka halaman penduduk akan di tampilkan seperti gambar di bawah:

![kependudukan](https://user-images.githubusercontent.com/5483330/131098263-8e5b3b44-db24-4899-9076-d791afb94fd4.jpg)

## Import Data Penduduk

Untuk import data penduduk silakan pilih tombol import seperti gambar di bawah

![import penduduk](https://user-images.githubusercontent.com/5483330/131098732-b82e5f23-2bfa-4573-b9ba-b1e779081b61.jpg)

setelah itu akan muncul halaman import ,#1 klik tulisan unduh kemudian simpan data pada file explorer, #2 telusuri  dan pilih file yang telah di unduh,#3 Klik tombol simpan untuk menyimpan import data.

![form import](https://user-images.githubusercontent.com/5483330/131099241-51f91be4-38c6-4191-972e-1b22d4433b1f.jpg)

Berikut merupakan contoh data yang di tampilkan di halaman penduduk setelah di import:

![contoh data import ](https://user-images.githubusercontent.com/5483330/131238292-6b46f4cd-a51d-47ed-aa93-2cf70036c5bc.jpg)

### Catatan

jika data sudah selesai di import, tapi data penduduk tidak perubahan atau penambahan, gunakan perintah berikut : 

`php artisan queue:listen`

sumber : https://github.com/OpenSID/OpenDK/wiki/Tanya-Jawab#tanya-kenapa-setiap-melakukan-impor-atau-sinkronisasi-data-tsb-tidak-masuk-ke-database
