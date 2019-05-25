Berikut ini langkah-langkah untuk mengupdate script OpenDK (versi terbaru dari Github) di cPanel (Shared Hosting)

### Asumsi

Prosedur update ini berasumsi:

1. Struktur folder di hosting cPanel adalah hasil install mengikuti prosedur di [[Install-di-cPanel]]. Yaitu, script utama tersimpan di folder `opendk` dan isi folder _public_ telah dipindahkan ke folder `public_html`.
2. cPanel menyediakan menu sbb. Gunakan hosting (seperti yg disediakan OpenDesa) yang menyediakan menu-menu itu.
    * _Files > Git Version Control_, dan
    * _Advanced > Terminal_

### File OpenDK yang tidak boleh ditimpa

File yang diubah khusus untuk keperluan instalasi kecamatan tidak boleh ditimpa pada waktu melakukan update OpenDK ke versi baru.

File di folder `opendk` yang tidak boleh ditimpa:

* `.env`

File di folder `public_html` yang tidak boleh ditimpa:

* folder `upload`
* `.htaccess`
* `favicon.ico`
* `index.php`
* `storage`

### Siapkan repository OpenDK supaya bisa update menggunakan _git_

Langkah berikut ini hanya perlu dilakukan satu kali. Kalau repository OpenDK sudah ada, langkah berikut tidak perlu dilakukan lagi.

#### Pasang repository OpenDK menggunakan Git
1. Login ke cPanel
1. Buka _Files > Git Version Control_
1. Create repository baru
1. Di isian Clone URL, masukkan url https://github.com/OpenDK/OpenDK.git
1. Di isian Repository Path dan Repository Name gunakan nama default OpenDK
1. Tekan tombol _Create_

#### Buat file `.cpanel.yml` untuk repository OpenDK
1. Buka cPanel _Files > File Manager_. Perhatikan dan catat nama instalasi yang ada di menu navigasi di bagian atas sesudah `/home/` 
1. Masuk ke folder `repositories/OpenDK`
1. Buat file baru .`cpanel.yml`. Perhatikan ada titik di awal nama file. File seperti ini defaultnya tidak tampil, yaitu 'hidden'. Untuk menampilkan file yang ‘hidden’ klik setting -> centang 'show hidden'.
1. Salin ke file itu script di bawah ini  :
```
---
deployment:
  tasks:
    - export DEPLOYPATH=/home/<instalasi>/opendk
    - export PUBLICPATH=/home/<instalasi>/public_html
    - /bin/cp -rf * $DEPLOYPATH
    - /bin/cp -rf public/bower_components public/css public/img public/installer public/js  $PUBLICPATH
```
1. Ubah baris lokasi sasaran DEPLOYPATH dan PUBLICPATH sesuai dengan path instalasi
1. Simpan file `.cpanel.yml`

#### Commit file `.cpanel.yml` ke repository OpenDK
1. Di cPanel, buka _Advanced > Terminal_
1. Ketikkan `cd repositories/OpenDK` + Enter
1. Ketikkan `git config --global user.email “<email anda>"` + Enter
1. Ketikkan `git config -- global user.name “<nama anda>”` + Enter
1. Ketikkan `git status` + Enter, dan yakinkan hasilnya melaporkan adanya penambahan file `.cpanel.yml`
1. Ketikkan `git add .` + Enter
1. Ketikkan `git commit -m “Tambah .cpanel.yml”` + Enter
1. Ketikkan `git status` + Enter, dan yakinkan hasilnya melaporkan tidak ada perubahan

### Update script OpenDK 
Setelah semua persiapan di atas telah dilakukan, script OpenDK dapat diupdate mengikuti langkah-langkah berikut.

#### Backup database 
1. Di cPanel, buka _Database > Phpmyadmin_ 
1. Pilih database yang digunakan
1. Export ke komputer lokal, simpan di tempat yang aman

#### Update repository OpenDK (masukkan script terbaru langsung dari Github)

1. Pergi ke dashboard cPanel
1. Buka _File > Git Version Control_
1. Klik Kelola (atau Manage) untuk repository OpenDK
1. Klik tab _Pull or Deploy_
1. Klik _Update from Remote_
1. Apabila terjadi error “fatal: Not possible to fast-forward, aborting.", hapus git repository dan buat ulang:
    1. Di _File Manager_, hapus folder `repositories/OpenDK`
    1. Buat repository OpenDK dari awal lagi (lihat prosedur di atas).

#### Deploy script OpenDK
Proses berikut akan menimpa script OpenDK di folder `opendk` dan `public_html` dengan script versi baru, kecuali file ubahan kecamatan yang tidak boleh ditimpa.

1. Di cPanel, buka _Files > Git Version Control_
1. Klik Kelola (atau Manage) untuk repository OpenDK
1. Klik tab Pull or Deploy
1. Klik Deploy HEAD Commit
1. Buka _Files > File Manager_, dan yakinkan script OpenDK telah disalin ke folder `opendk` dan `public_html`

#### Jalankan migrasi
Jalankan proses berikut untuk mengubah struktur database sesuai dengan kebutuhan versi OpenDK yang baru.

1. Di browser, buka `<URL aplikasi>/update` (misalnya: `https://luak.opendesa.id/update`)

Kalau tidak ada perubahan database untuk versi OpenDK yang baru ini, layar kosong akan tampil dengan pesan 'Sorry, the page you are looking for could not be found.'

