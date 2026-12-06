# Deployment

There is no CI workflow or hosting config in the repository (`.github/` holds only issue templates and `FUNDING.yml`). The app runs locally only.

## Local Docker stack

[`.tools/docker/docker-compose.yml`](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/.tools/docker/docker-compose.yml) (project `weatherapp-project`):

| Service | Image / build | Host port |
| --- | --- | --- |
| `mysql` | mysql:8.0 | 3307 |
| `backend` | `Dockerfile.backend` | 8000 |
| `frontend` | `Dockerfile.frontend`, runs `npm install && npm run dev -- --host 0.0.0.0` | 5173 |
| `phpmyadmin` | phpmyadmin:latest | 8080 |

[`backend-entrypoint.sh`](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/.tools/docker/backend-entrypoint.sh) waits for MySQL, creates `.env` from `.env.example` if missing, runs `composer install`, `key:generate`, `storage:link` and then `php artisan migrate:fresh --seed --force`. Scripts: `start.sh` / `start.bat`, `stop.sh` / `stop.bat`, `test.sh`, and a `Makefile`. A `docker-compose.override.yml.example` is provided for local overrides. Full notes in [`.tools/docker/README.md`](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/.tools/docker/README.md) and [`MANUAL.md`](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/.tools/docker/MANUAL.md).

## Environment variables

Backend [`.env.example`](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/backend/.env.example):

| Name | Purpose |
| --- | --- |
| `OPENWEATHER_API_KEY` | OpenWeatherMap key, read with `env()` in `WeatherController` and `UserCityController` |
| `APP_NAME`, `APP_ENV`, `APP_KEY`, `APP_DEBUG`, `APP_URL`, `APP_TIMEZONE` | Application basics |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE`, `APP_FAKER_LOCALE` | Locale |
| `APP_MAINTENANCE_DRIVER`, `APP_MAINTENANCE_STORE`, `BCRYPT_ROUNDS` | Maintenance mode, hashing cost |
| `LOG_CHANNEL`, `LOG_STACK`, `LOG_DEPRECATIONS_CHANNEL`, `LOG_LEVEL` | Logging |
| `DB_CONNECTION`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD` | MySQL connection |
| `SESSION_*`, `CACHE_STORE`, `CACHE_PREFIX`, `BROADCAST_CONNECTION`, `FILESYSTEM_DISK`, `QUEUE_CONNECTION` | Laravel drivers |
| `MEMCACHED_HOST`, `REDIS_*`, `MAIL_*`, `AWS_*` | Optional services (not used by the app code) |
| `VITE_APP_NAME` | App name for Vite |

Docker [`.tools/docker/.env.example`](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/.tools/docker/.env.example): `APP_NAME`, `APP_ENV`, `APP_DEBUG`, `DB_*`, `MYSQL_ROOT_PASSWORD`, `OPENWEATHER_API_KEY`, `FRONTEND_PORT`, `BACKEND_PORT`, `MYSQL_PORT`, `PHPMYADMIN_PORT`, `VITE_API_URL`.
