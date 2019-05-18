### Install di cPanel shared hosting

https://dev.to/asapabedi/deploying-laravel-5-applications-on-shared-hosting-without-the-use-of-ssh--16a6

Unduh rilis terbaru dari https://github.com/OpenSID/OpenDK dalam format .zip. File OpenDK-master.zip akan terunduh.

Buka cPanel di hosting anda.

[Screenshot cPanel]

Klik 'File Manager'

Klik 'Upload`

Unggah OpenDK-master.zip ke root directory – bukan ke public_html.

Extract OpenDK-master.zip ke folder `opendk`. Hasil di cPanel file manager akan seperti berikut:

[screenshot cPanel File manager]

Buka folder opendk dan pindahkan (MOVE) semua file di dalam folder `public` ke folder `public_html`. Hapus folder `public` yang sekarang seharusnya sudah kosong.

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

sesuai dengan nama folder tempat file OpenDK di-ekstraksi

Buat database untuk OpenDK di cPanel.

Di cPanel gunakan Mysql Database Wizard untuk membuat database dan user. Kemudian assign user ke database dengan memberikan all privileges. Catat username dan password yang  digunakan.

Buat file `.env`.

Hapus file `storage/installed`.


