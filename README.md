# FCT-Track

Live position board, position-time history and shift scheduling for FAA Contract Towers. A Reality Aviation product. (Working name.)

## Local development

Requirements: PHP 8.3+, Composer, Node 20+, PostgreSQL 16.

```sh
git clone https://github.com/beals-tyler/fct-track
cd fct-track
composer install
npm install
cp .env.example .env        # then set DB_PASSWORD
php artisan key:generate
php artisan migrate
composer run dev            # app at http://localhost:8000
```

Create the database first, for example:

```sh
createuser -P fct            # choose a password, put it in .env
createdb -O fct fct_track
```

## Tests

```sh
php artisan test
```

## Mirroring to the Reality-Aviation org

```sh
git remote add org git@github.com:Reality-Aviation/fct-track.git   # once
git push org main
```
