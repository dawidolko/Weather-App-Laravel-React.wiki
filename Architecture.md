# Architecture

## Folder structure

```text
Weather-App-Laravel-React/
├── backend/                         # Laravel API
│   ├── app/Http/Controllers/
│   │   ├── AuthController.php       # register, login, logout, update user
│   │   ├── UserCityController.php   # tracked cities, refresh, history
│   │   └── WeatherController.php    # search (current) and forecast
│   ├── app/Models/                  # City, WeatherData, User
│   ├── database/migrations/         # users, tokens, cities, user_cities, weather_data
│   └── routes/api.php
├── frontend/                        # React + Vite
│   └── src/
│       ├── Context/AuthContext.jsx  # token, user, login/logout
│       ├── components/              # Navbar, Hero, Map, Counter, Product (search, chart, forecast)...
│       └── pages/                   # Home, About, Blog, Faq, Auth (login, register, settings, city history)
├── database/                        # ERD, SQL dump, city list JSON
├── docs/                            # documentation, screenshots
└── .tools/docker/                   # compose, Dockerfiles, Makefile, scripts
```

## API

| Method | Path | Guard | Purpose |
| --- | --- | --- | --- |
| GET | `/api/user` | sanctum | Current user |
| POST | `/api/register` | none | Create an account |
| POST | `/api/login` | none | Issue a token |
| POST | `/api/logout` | sanctum | Revoke the token |
| POST | `/api/user/update` | sanctum | Update account details |
| GET | `/api/user/cities` | sanctum | Tracked cities |
| POST | `/api/user/add-city` | sanctum | Track a city |
| POST | `/api/user/remove-city` | sanctum | Stop tracking |
| GET | `/api/user/update-weather` | sanctum | Fetch and store readings for all tracked cities |
| GET | `/api/city-history/{cityId}` | sanctum | Stored readings for one city |
| GET | `/api/weather?q=` | none | Current weather by name; upserts the city and stores a reading |
| GET | `/api/weather/forecast?lat=&lon=` | none | Five-day forecast |

## Data model

```mermaid
erDiagram
    USERS ||--o{ USER_CITIES : tracks
    CITIES ||--o{ USER_CITIES : "tracked by"
    CITIES ||--o{ WEATHER_DATA : readings
```

`cities` holds the OpenWeatherMap city id, name, country, coordinates and timezone. `weather_data` holds one reading: temperature, feels-like, pressure, humidity, clouds, wind, visibility, rain, snow and a description.

## Data flow

```mermaid
flowchart LR
    R[React app :5173] -->|Axios, Bearer token| L[Laravel API :8000]
    L -->|HTTP, API key| O[OpenWeatherMap 2.5]
    O --> L
    L -->|store reading| DB[(MySQL weather_data)]
    DB -->|city history| L
    L --> R
```

The token from `/api/login` is kept in `localStorage` and sent as `Authorization: Bearer`. Pages behind login use `PrivateRoute`.
