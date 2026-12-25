# Weather App

![Weather App: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Weather-App-Laravel-React/images/banner.jpg)

Weather App is a Laravel JSON API with a React front end. It looks up current weather and a five-day forecast from OpenWeatherMap, and stores every reading it fetches in MySQL. A signed-in user keeps a list of tracked cities and can see each city's stored readings as a chart.

The two halves run separately: Laravel with Sanctum token authentication in `backend/`, React with Vite in `frontend/`. The OpenWeatherMap key stays on the server; the browser only talks to Laravel.

There is no hosted demo; the app runs locally (see [[Getting Started|Getting-Started]]).

## Features

- City search by name (`/api/weather?q=`) with current conditions, stored on each lookup
- Five-day forecast by coordinates (`/api/weather/forecast`)
- Registration, login and logout with Sanctum tokens
- Tracked cities per account (add, remove, list) and a refresh endpoint for all of them
- Reading history per city, drawn with Recharts
- Site pages: home, about, blog, FAQ, settings, "my cities"
- Forms with Formik and Yup; animations with Framer Motion and react-scrollama
- Screenshots and Lighthouse results in [`docs/Screenshots`](https://github.com/dawidolko/Weather-App-Laravel-React/tree/main/docs/Screenshots)
- An accessibility panel on every page (text size, contrast, font, motion)

![Current conditions for a selected city](https://raw.githubusercontent.com/dawidolko/Weather-App-Laravel-React/main/docs/Screenshots/home2.png)

![A chart of stored readings for one city](https://raw.githubusercontent.com/dawidolko/Weather-App-Laravel-React/main/docs/Screenshots/home4.png)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), laravel/sanctum ^4.0 |
| Weather data | OpenWeatherMap API 2.5 (`/weather`, `/forecast`, metric units) |
| Database | MySQL (`weather_app`) |
| Frontend | React 18, react-router-dom 7, Vite 6, Sass, Axios, Recharts, Formik, Yup, Framer Motion |
| Lint | ESLint 8 with React plugins |
| Local stack | Docker Compose (MySQL 8.0, backend, frontend, phpMyAdmin) |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT, see [LICENSE](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/LICENSE).
