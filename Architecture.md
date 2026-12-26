# Architecture

## Folder structure

```text
Weather-App-Laravel-React/
├── backend/                         # Laravel API
│   ├── app/Http/Controllers/
│   │   ├── AuthController.php       # register, login, logout, update user
│   │   ├── DemoController.php       # guest accounts of the public demo
│   │   ├── UserCityController.php   # saved cities, refresh, history
│   │   └── WeatherController.php    # places, the weather of a city or a position
│   ├── app/Weather/                 # OpenMeteo, OpenWeather, the daily budget
│   ├── app/Models/                  # City, WeatherData, User
│   ├── database/migrations/         # users, tokens, cities, user_cities, weather_data, counters
│   ├── tests/Feature/               # weather, accounts, limits, demo
│   └── routes/api.php
├── frontend/                        # React + Vite
│   ├── tests/                       # units, clocks, sentences
│   └── src/
│       ├── api.js                   # the one way to the API
│       ├── components/              # CitySearch, Now, Meteogram, Days, Sun, History...
│       ├── pages/                   # Weather, MyCities, About, sign-in and account
│       ├── lib/                     # units, time, sky, sentences, loading
│       ├── Context/                 # session and units
│       ├── photos/                  # skies with their credits
│       └── styles/
├── database/                        # ERD, SQL dump, city list JSON
├── deploy/                          # the public demo in one container
├── docs/                            # documentation, screenshots
└── .tools/docker/                   # compose, Dockerfiles, Makefile, scripts
```

## API

| Method | Path | Guard | Purpose |
| --- | --- | --- | --- |
| POST | `/api/register`, `/api/login` | none | Create an account, issue a token |
| POST | `/api/demo/login` | none | A guest account, only in the demo |
| GET | `/api/user` | sanctum | Current user |
| POST | `/api/logout` | sanctum | Revoke the token |
| POST | `/api/user/update` | sanctum | Change the account; a new password needs `current_password` |
| GET | `/api/user/cities` | sanctum | Saved cities |
| POST | `/api/user/add-city`, `/api/user/remove-city` | sanctum | Save a city, take it off the list |
| GET | `/api/user/update-weather` | sanctum | Refresh the three oldest readings; `left` says how many wait |
| GET | `/api/city-history/{cityId}` | sanctum | Stored readings of one city |
| GET | `/api/places?q=` | none | Up to six places whose name begins like this |
| GET | `/api/weather?q=`, `/api/weather/city/{id}` | none | The weather of a city: now, `hours`, `days` |
| POST | `/api/weather/here` | none | Current conditions for `lat` and `lon` in the body; nothing is stored |
| GET | `/api/weather/forecast?lat=&lon=` | none | Five-day forecast |

## Data model

```mermaid
erDiagram
    USERS ||--o{ USER_CITIES : saves
    CITIES ||--o{ USER_CITIES : "saved by"
    CITIES ||--o{ WEATHER_DATA : readings
```

`weather_data` holds one reading: temperature, feels-like, pressure, humidity, clouds, wind, visibility, rain, snow and a description. A reading is saved at most once in half an hour. `counters` and `counters_locks` hold the daily budgets, apart from the cache.

## Data flow

```mermaid
flowchart LR
    R[React app :5173] -->|/api, Bearer token| L[Laravel API :8000]
    L -->|HTTP| O[Open-Meteo or OpenWeatherMap]
    O --> L
    L -->|store reading| DB[(weather_data)]
    DB -->|city history| L
    L --> R
```

The forecasts and the suggestions have a daily budget each (`WEATHER_DAILY_LIMIT`, `PLACES_DAILY_LIMIT`), and one address gets a tenth of it. The token is kept in `localStorage` and sent as `Authorization: Bearer`.
