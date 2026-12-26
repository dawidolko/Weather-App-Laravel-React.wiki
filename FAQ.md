# FAQ

### Do I need an API key?

No. Without a key the weather comes from Open-Meteo, which is free for non-commercial use. With `OPENWEATHER_API_KEY` in `backend/.env` it comes from OpenWeatherMap.

### The key is set but the weather still comes from Open-Meteo.

The key is read in `config/services.php`. After `php artisan config:cache` a change of `.env` is not seen until you run `php artisan config:clear`.

### Can I run the backend on another host or port?

Yes. In development set `API_TARGET` for Vite, which passes `/api` on to `http://127.0.0.1:8000` by default. For a build set `VITE_API_URL` to the address of the API.

### Is the token stored in a cookie?

No. `AuthContext.jsx` keeps the token in `localStorage`.

### Does the history fill up by itself?

A saved city has its last two days at once. Later readings are stored when the city is opened or refreshed, or when a signed-in user calls `GET /api/user/update-weather`, which takes the three oldest at a time. There is no scheduler in the repository; run that endpoint on a schedule yourself if you want a regular archive.

### The page says that the weather is old.

The weather service did not answer or the daily budget is used up. The last answer of twelve hours is shown then, with its time.

### My Docker data disappeared after a restart.

The backend entrypoint runs `php artisan migrate:fresh --seed --force` on every container start, which drops all tables. Comment that line out in `backend-entrypoint.sh` to keep data.

### Which ports are used?

`php artisan serve` on 8000 and Vite on 5173 locally. Docker: frontend 5173, backend 8000, phpMyAdmin 8080, MySQL 3307.

### Which versions are used?

`composer.json` requires Laravel ^12.0. `frontend/package.json` has Vite ^6.0.0.

### The frontend start script wiped my lockfile.

`frontend/start.sh` runs `rm -rf node_modules package-lock.json` and `npm cache clean --force` before installing. Use `npm install` and `npm run dev` instead if you want to keep the lockfile.
