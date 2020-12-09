## 2020-12-09:

Setup untuk menjalankan API:

Jalankan composer update di terminal untuk menambahkan packages tymon/jwt-auth

`composer install`

Jalankan command migrasi untuk menambahkan table

`php artisan migrate`

Tambahkan config JWT_SECRET pada config `.env` lalu jalankan command untuk generate jwt secret

`php artisan jwt:secret`

Ubah config `.env` QUEUE_DRIVER=file menjadi QUEUE_DRIVER=database pada config .env
Jalankan command queue listen untuk background job

`php artisan queue:listen`