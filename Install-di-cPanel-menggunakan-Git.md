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

### Siapkan data kecamatan anda

Ikuti petunjuk di https://github.com/OpenSID/OpenDK/wiki/Install-di-cPanel untuk menyiapkan data kecamatan , menggunakan fitur File Manager di cPanel.

### Siapkan file setting aplikasi

Salin file `.env.example` ke `.env`.
Edit bagian file itu seperti diperlihatkan di gambar berikut.

### Isi database siap untuk dijalankan

```
php artisan migrate
php artisan db:seed
```

### Ganti folder `public_html`

Hapus folder `public_html` dan ganti dengan symlink ke folder `opendk/public`.

Lakukan dari folder `root`
```
cd ..
rm –rf public_html
ln –s opendk/public public_html
```




