Berikut ini langkah-langkah untuk mengupdate script OpenDK (versi terbaru dari Github) di cPanel (Shared Hosting)

### Asumsi

Prosedur update ini berasumsi:

1. Struktur folder di hosting cPanel seperti hasil install mengikuti prosedur di [[Install-di-cPanel]]. Yaitu, script utama tersimpan di folder `opendk` dan isi folder _public_ telah dipindahkan ke folder `public_html`.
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

### Siapkan repository supaya bisa update menggunakan _git_


