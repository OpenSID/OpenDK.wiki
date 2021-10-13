1. Clone dan Install OpenDK
2. Buat `.env`
3. Buat dataabse
4. Jalankan 
```
composer install / composer update
php artisan key:generate
php artisan storage:link
php artisan queue:listen
php artisan migrate
php artisan db:seed --class="ContohDatabaseSeeder"
```