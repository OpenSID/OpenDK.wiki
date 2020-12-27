Prosedur ini untuk pengembang melakukan uji setting OpenSID dan OpenDK telah siap untuk sinkronisasi menggunakan API OpenDK. Lakukan menggunakan instalasi OpenSID dan OpenDK lokal.

Ini dilakukan pada instalasi awal. Pastikan menggunakan commit terbaru branch `master` OpenDK dan branch `rilis` (atau `rilis-dev`) OpenSID Premium.

## Di OpenDK

1. Di file `.env` gunakan contoh `KD_DEFAULT_PROFIL=53.06.13` yg ada di `.env.example`
2. Di terminal, jalankan:
```
php artisan db:wipe
php artisan migrate
php artisan db:seed
php artisan queue:listen
```

## Di OpenSID Premium

1. Di Info Desa > Identitas Desa, pilih desa Lebanuba (kode desa `53.06.13.2002`.
2. Di Pengaturan Aplikasi, masukkan setting OpenDK:
```
opendk_server
opendk_username
opendk_password
```
3. Di Pengaturan > Database > Sinkronisasi

