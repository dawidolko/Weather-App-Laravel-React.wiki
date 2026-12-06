# FAQ

### Weather search returns an error.

The backend needs `OPENWEATHER_API_KEY` in `backend/.env`. The Docker compose file also sets `OPENWEATHER_API_KEY` for the backend container; replace it with your own key.

### The key is set but the backend still sends none.

The controllers read the key with `env('OPENWEATHER_API_KEY')`, not through `config()`. After `php artisan config:cache`, `env()` returns null outside config files. Run `php artisan config:clear` or do not cache the config.

### Can I run the backend on another host or port?

Not without code changes. The React code calls `http://127.0.0.1:8000/api/...` directly in `src/Context/AuthContext.jsx`, `src/components/Product/` and `src/pages/Auth/`. `VITE_API_URL` is set in Docker but the code does not read it. `vite.config.js` also proxies `/api` to `http://127.0.0.1:8000`.

### Is the token stored in a cookie?

No. The README says cookie, but the code stores the token and user in `localStorage` (`AuthContext.jsx`, `Login.jsx`, `Register.jsx`).

### Does the history fill up by itself?

No. Readings are stored only when a city is searched, added, or when a signed-in user calls `GET /api/user/update-weather`. There is no scheduler in the repository; run that endpoint on a schedule yourself if you want a regular archive.

### My Docker data disappeared after a restart.

The backend entrypoint runs `php artisan migrate:fresh --seed --force` on every container start, which drops all tables. Comment that line out in `backend-entrypoint.sh` to keep data.

### Which ports are used?

`php artisan serve` on 8000 and Vite on 5173 locally. Docker: frontend 5173, backend 8000, phpMyAdmin 8080, MySQL 3307.

### Which versions are used?

`composer.json` requires Laravel ^12.0 (README says 11). `frontend/package.json` has Vite ^6.0.0 (README says 5).

### The frontend start script wiped my lockfile.

`frontend/start.sh` runs `rm -rf node_modules package-lock.json` and `npm cache clean --force` before installing. Use `npm install` and `npm run dev` instead if you want to keep the lockfile.
