## Fitur cPanel yang diperlukan

Gunakan hosting yang menyediakan:
1. Menu Terminal
2. Composer yang bisa diakses melalui Terminal
3. Artisan yang bisa diakses melalui Terminal

Jika kesulitan mencari hosting yang memenuhi syarat, dapat menggunakan Layanan Hosting OpenDesa (https://www.opendesa.id/mengonlinekan-opensid/).

## Langkah install OpenDK

Langkah berikut adalah untuk menginstall OpenDK di folder `root`, bukan di subdomain atau subfolder.

### Siapkan database untuk OpenDK

Gunakan fitur MySQL di cPanel untuk membuat database untuk OpenDK.

### Pasang script OpenDK ke folder `opendk`

1. Login ke cPanel
2. Masuk ke menu Terminal
3. Pasang script OpenDK ke dalam folder `opendk`, menggunakan command Terminal sebagai berikut:

`git clone https://github.com/OpenSID/OpenDK.git opendk`

4. Masuk ke folder `opendk` dan siapkan script OpenDK, dengan command Terminal sebagai berikut:
```
cd opendk
composer install
```

### Siapkan file setting aplikasi

Salin file `.env.example` ke `.env`.
Edit bagian file itu seperti diperlihatkan di gambar berikut.

![](https://user-images.githubusercontent.com/57283157/100545982-543f1880-3291-11eb-8ec2-d643fe09af06.JPG)

### Isi database siap untuk dijalankan
Masuk ke folder `opendk` dan jalankan perintah di bawah ini dengan menggunakan TERMINAL/COMMAND PROMPT

```
php artisan migrate
php artisan db:seed
```
### Siapkan link `public/storage`

Buat symbolic link supaya `pubic/storage` mengarah ke `storage/app/public` Ini diperlukan untuk mengakses file, seperti image, di folder `storage/app/public`. Masuk ke folder `opendk` dan lakukan:

```
php artisan storage:link
```

### Ganti folder `public_html`

Hapus folder `public_html` dan ganti dengan symlink ke folder `opendk/public`.

Lakukan dari folder `root`
```
cd ..
rm –rf public_html
ln –s opendk/public public_html
```

Catatan : untuk pengguna share hosting (cpanel) jika tidak dapat menghapus folder public_html silahkan jalankan perintah `mv public_html public_html_backup`



