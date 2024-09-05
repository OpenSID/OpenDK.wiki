## 2020-12-23:

Proses yg umum dilakukan pada setiap update:

Jalankan composer update di terminal untuk menambahkan packages baru yg ditambahkan pada update

`composer update`

Jalankan command migrasi untuk menyesuaikan struktur database

`php artisan migrate`

Jalankan command seeder

`php artisan db:seed`

Kalau belum dilakukan, tambahkan config JWT_SECRET pada config `.env` lalu jalankan command untuk generate jwt secret

`php artisan jwt:secret`

Clear config cache supaya feed dikenali

`php artisan config:clear`

Ubah config QUEUE_DRIVER=file menjadi QUEUE_DRIVER=database pada config `.env`
Jalankan command queue listen untuk background job. Di terminal, proses ini akan jalan terus, kecuali dicancel.

`php artisan queue:listen`

## Update dari Opendk V.22.03 atau lebih lama ke versi v22.04
jika melakukan update dari versi V.22.03 atau versi yang lebih lama ke versi V.22.04 . semua user role nya akan direset, untuk masuk sebagai super-admin gunakan user admin@mail.com
