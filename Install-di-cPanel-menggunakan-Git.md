## Fitur cPanel yang diperlukan

Gunakan hosting yang menyediakan:
1. Menu Terminal
2. Composer yang bisa diakses melalui Terminal
3. Artisan yang bisa diakses melalui Terminal

Jika kesulitan mencari hosting yang memenuhi syarat, dapat menggunakan Layanan Hosting OpenDesa (https://www.opendesa.id/mengonlinekan-opensid/).

## Langkah install OpenDK

Langkah berikut adalah untuk menginstall OpenDK di folder root, bukan di subdomain atau subfolder.

1. Login ke cPanel
2. Masuk ke menu Terminal
3. Pasang script OpenDK ke dalam folder `opendk`, menggunakan command Terminal sebagai berikut:

`git clone https://github.com/OpenSID/OpenDK.git opendk`

4. Masuk ke folder `opendk` dan siapkan script OpenDK, dengan command Terminal sebagai berikut:
```
cd opendk
composer install
```

