## Install di cPanel shared hosting

OpenDK saat ini diinstall per kecamatan. Sebelum mulai, siapkan dulu data kecamatan anda, termasuk profil, data umum dan daftar desa di kecamatan anda.

### Unduh OpenDK

Unduh rilis terbaru dari https://github.com/OpenSID/OpenDK dalam format .zip. File `OpenDK-master.zip` akan terunduh.

### Siapkan Data Kecamatan anda

Ekstrak `OpenDK-master.zip`

Cari folder `database/seeds`. Di dalam folder itu ubah file berikut dan ganti data yang ada dengan data kecamatan anda:

1. `database/seeds/DasProfilTableSeeder.php` - Ubah file ini untuk mengisi data profil kecamatan anda. Tidak semua data perlu diisi. Yang harus diisi adalah data berikut. Data lainnya dapat diubah di form isian OpenDK.
```
                'id' => 1,
                'provinsi_id' => '11',
                'kabupaten_id' => '11.07',
                'kecamatan_id' => '11.07.62',
```

![data-profil](https://user-images.githubusercontent.com/249563/57965165-94cb8f80-7994-11e9-881b-2677306f506d.jpg)


2. `database/seeds/DasDataUmumTableSeeder.php` - Ubah file ini untuk mengisi data umum kecamatan anda. Tidak semua data perlu diisi. Yang harus diisi adalah data berikut. Data lainnya dapat diubah di form isian OpenDK.
```
                'id' => 1,
                'profil_id' => 1,
                'kecamatan_id' => '11.07.62',
```

![data-umum](https://user-images.githubusercontent.com/249563/57965166-95642600-7994-11e9-9601-4e501b0aaf07.jpg)

3. `database/seeds/DasDataDesaTableSeeder.php` - Ubah file ini untuk mengisi daftar desa di kecamatan anda. Tidak semua data perlu diisi. Yang harus diisi adalah data berikut untuk setiap desa. Data lainnya dapat diubah di form isian OpenDK.
```
                'id' => 1,
                'desa_id' => ' 11.07.62.2001',
                'kecamatan_id' => '11.07.62',
```

![data-desa](https://user-images.githubusercontent.com/249563/57965164-94cb8f80-7994-11e9-9f23-c9843966e27a.jpg)

4. Sesudah file-file di atas diubah, compress kembali ke dalam file OpenDK-master.zip, untuk diunggah ke hosting.

### Unggah OpenDK ke hosting

1. Buka cPanel di hosting anda.

![cpanel](https://user-images.githubusercontent.com/249563/57964911-b32f8c00-7990-11e9-9dc1-c1c2eb984a84.jpg)

2. Klik _File Manager_
3. Klik _Upload_. Unggah `OpenDK-master.zip` ke root directory, tidak ke folder `public_html`.
4. Extract `OpenDK-master.zip` ke folder `opendk`. Hasil di cPanel _File Manager_ akan seperti berikut:

![file-manager](https://user-images.githubusercontent.com/249563/57964912-b32f8c00-7990-11e9-8206-928d9f66866c.jpg)

5. Buka folder `opendk` dan pindahkan (MOVE) semua file di dalam folder `public` ke folder `public_html`. Hapus folder `public` yang sekarang seharusnya sudah kosong.

### Ubah file `index.php`

Masuk ke folder `public_html` dan cari file `index.php`. Klik-kanan pada file itu dan pilih `Code Edit` dari menu.

Tab baru akan terbuka menunjukkan editor cPanel.

Ubah baris 24 dan 38 dari

```
require __DIR__.'/../vendor/autoload.php';
...
...
$app = require_once __DIR__.'/../bootstrap/app.php';
```
menjadi
```
require __DIR__.'/../opendk/vendor/autoload.php';
...
...
$app = require_once __DIR__.'/../opendk/bootstrap/app.php';
```

sesuai dengan nama folder tempat file OpenDK di-ekstraksi.

Simpan perubahan yang telah dibuat.

### Siapkan database untuk OpenDK

Di cPanel gunakan Mysql Database Wizard untuk membuat database dan user. Kemudian assign user ke database dengan memberikan all privileges. Catat nama database, username dan password yang digunakan.

### Install

1. Copy file `.env.example` ke file `.env`.
2. Hapus file `storage/installed` kalau ada.
3. Di browser anda, buka url aplikasi anda, misalnya `demo.opendk.my.id`.
4. Installer akan otomatis terbuka. Klik _Cek Kebutuhan_.

![dk-installer-1](https://user-images.githubusercontent.com/249563/57964574-744b0780-798b-11e9-964f-8667472c8636.jpg)

5. Periksa semua _Kebutuhan Server_ terpenuhi (hijau). Klik _Cek Hak Akses_.

![dk-installer-2](https://user-images.githubusercontent.com/249563/57964575-744b0780-798b-11e9-8594-9a57de6ba132.jpg)

6. Periksa semua _Hak Akses_ terpenuhi (hijau). Klik _Konfigurasi Lingkungan_.

![dk-installer-3](https://user-images.githubusercontent.com/249563/57964576-744b0780-798b-11e9-8b1a-97f94c75cd49.jpg)

7. Pilih _Classic Text Editor_.

![dk-installer-4 1](https://user-images.githubusercontent.com/249563/57964661-deb07780-798c-11e9-962c-43a8cc3fcaff.jpg)

8. Di _Classic Environment Editor_, ubah teks untuk file `.env` seperti ditunjukkan di gambar berikut. Setelah menyimpan file `.env`, klik _Simpan dan Pasang` untuk menjalankan install.

![dk-installer-4](https://user-images.githubusercontent.com/249563/57964577-74e39e00-798b-11e9-93e2-9e589ed3c0d0.jpg)

9. Tampilan berikut menunjukkan install telah berhasil. Klik _Klik disini untuk keluar_ untuk membuka OpenDK.

![dk-installer-5](https://user-images.githubusercontent.com/249563/57964578-74e39e00-798b-11e9-842c-30ff4b7a1170.jpg)
![dk-installer-6](https://user-images.githubusercontent.com/249563/57964579-757c3480-798b-11e9-8a43-e408cc2734c7.jpg)


### Baca Juga

* https://dev.to/asapabedi/deploying-laravel-5-applications-on-shared-hosting-without-the-use-of-ssh--16a6
