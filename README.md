# Laravel Docker Setup

## Quick start
1. Create a new Laravel project in `src/`:

```bash
docker compose run --rm app composer create-project laravel/laravel .
```

2. Update `src/.env` database settings:

```bash
sed -i '' -e 's/^DB_HOST=.*/DB_HOST=db/' \
  -e 's/^DB_DATABASE=.*/DB_DATABASE=laravel/' \
  -e 's/^DB_USERNAME=.*/DB_USERNAME=laravel/' \
  -e 's/^DB_PASSWORD=.*/DB_PASSWORD=secret/' src/.env
```

3. Generate app key:

```bash
docker compose run --rm app php artisan key:generate
```

4. Start containers:

```bash
docker compose up -d
```

5. Open http://localhost:8080 to see the Laravel welcome page.
