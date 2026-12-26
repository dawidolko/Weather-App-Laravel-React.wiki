# Weather App

![Weather App: a picture of the project above a band with its logo, its name and dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Weather-App-Laravel-React/images/banner.jpg)

Weather App shows the weather of any city now and hour by hour for a week, and keeps the readings of the cities you save. The first page needs no account: it opens with the city of your time zone, a search with suggestions and one long drawing of sky, temperature, rain and wind on a shared time axis.

The two halves run separately: a Laravel API with Sanctum tokens in `backend/`, React with Vite in `frontend/`. The weather comes from Open-Meteo without any key, or from OpenWeatherMap when a key is set. The browser only talks to Laravel, so a key stays on the server.

**Live demo:** [weather.dawidolko.pl](https://weather.dawidolko.pl) · **Version:** 2.0.0, see the [changelog](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/CHANGELOG.md)

## Features

- Search with suggestions while you type, and an address for every city; "Where I am" asks for the location after a click and saves it nowhere
- A week hour by hour in one drawing: clouds, temperature, rain with its chance, wind and night. The same numbers are in a table
- The weather in sentences: when rain begins and ends, the temperatures to expect, the comparison with yesterday
- Sunrise, sunset and the length of the day
- Saved cities with their history: temperature, humidity and pressure on scales of their own, from two days before the city was saved
- °C or °F with the units that go with them; light and dark theme
- The time of the reading and its source are always shown; when no fresh answer comes, the last one of twelve hours is shown and marked
- Photographs of real skies from Wikimedia Commons that follow the weather, listed in [CREDITS.md](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/CREDITS.md)
- An accessibility panel on every page (text size, contrast, font, motion)

![The weather of a city now, next to a photograph of the sky, above the hours](https://raw.githubusercontent.com/dawidolko/Weather-App-Laravel-React/main/docs/img/city.webp)

![A list of saved cities, one opened with lines of temperature, humidity and pressure](https://raw.githubusercontent.com/dawidolko/Weather-App-Laravel-React/main/docs/img/saved.webp)

## Tech stack

| Part | Technology |
| --- | --- |
| Backend | PHP ^8.2, Laravel ^12.0 (lockfile: 12.x), laravel/sanctum ^4.0 |
| Weather data | Open-Meteo without a key, or OpenWeatherMap API 2.5 with `OPENWEATHER_API_KEY` |
| Database | MySQL (`weather_app`); the public demo uses SQLite |
| Frontend | React 18, react-router-dom 7, Vite 6, plain CSS, charts in SVG |
| Lint | ESLint 8 with React plugins |
| Local stack | Docker Compose (MySQL 8.0, backend, frontend, phpMyAdmin) |

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT, see [LICENSE](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/LICENSE).
