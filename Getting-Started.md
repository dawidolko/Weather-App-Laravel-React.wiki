# Getting Started

## Prerequisites

- PHP 8.2 or newer (`"php": "^8.2"`) with Composer
- Node.js with npm (the README says 18 or newer)
- MySQL 8 or MariaDB
- Optional: an OpenWeatherMap API key. Without one the weather comes from Open-Meteo

## Backend

```bash
git clone https://github.com/dawidolko/Weather-App-Laravel-React.git
cd Weather-App-Laravel-React/backend
composer install
cp .env.example .env
php artisan key:generate
```

In `.env` set the `DB_*` values (database `weather_app`), and `OPENWEATHER_API_KEY` if you have a key. Then:

```bash
php artisan migrate --seed
php artisan serve          # http://127.0.0.1:8000
```

The seeder creates random users with Faker. `backend/start.sh` / `start.bat` do the same steps with XAMPP's MySQL client, including `composer require laravel/sanctum` and `migrate:fresh --seed`.

## Frontend

```bash
cd ../frontend
npm install
npm run dev                # http://localhost:5173
```

| Command | Script |
| --- | --- |
| `npm run dev` | `vite` |
| `npm start` | `vite dev` |
| `npm test` | `node --test tests/*.test.js` |
| `npm run build` | `vite build` |
| `npm run preview` | `vite preview` |
| `npm run lint` | `eslint . --ext js,jsx --report-unused-disable-directives --max-warnings 0` |

`frontend/start.sh` deletes `node_modules` and `package-lock.json`, clears the npm cache, reinstalls several packages, builds and runs `npm start`.

![The weather of a city on a phone](https://raw.githubusercontent.com/dawidolko/Weather-App-Laravel-React/main/docs/img/phone.webp)

## Docker

```bash
cd .tools/docker
docker compose up -d       # or ./start.sh, start.bat, make up
```

Frontend on http://localhost:5173, API on http://localhost:8000, phpMyAdmin on http://localhost:8080, MySQL on 3307. The [`Makefile`](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/.tools/docker/Makefile) has targets such as `up`, `down`, `logs`, `migrate`, `seed`, `fresh`, `test`, `backup` and `restore`. See [[Deployment]].

## Tests

```bash
cd backend
php artisan test
```

The tests cover the weather, the accounts, the limits and the demo. `npm test` in `frontend/` checks the units, clocks and sentences.
