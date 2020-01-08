Requirements:
* Nova credentials (Hvis man ikke har det: Fjern nova fra composer.json)
* .env fil klar

Hvordan man sætte hele projektet op:
* `git clone https://github.com/Wign/Wign-design-v2.git wign`
* `cd wign/laradock`
* `docker-compose up -d nginx mysql` (Or in PhpStorm: **Laradock run**)
* `bash enterWorkspace.sh` (Or in PhpStorm: **Bash into Workspace**)
* Write following commands:
* `Composer install`
* `php artisan key:generate`
* `php artisan migrate --seed`
* `php artisan passport:install`
* Log in database, find oauth_clients tabel, kopi secret hvor ID=2 og sæt det ind i `PASSPORT_CLIENT_SECRET=` i din `.env` fil
* Browser: [http://localhost/](http://localhost/)
* Vupti! Nyd det!