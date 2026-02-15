# Weather App Laravel React

[![Build](https://img.shields.io/github/actions/workflow/status/dawidolko/Weather-App-Laravel-React/Build.yml?label=build&logo=github)](https://github.com/dawidolko/Weather-App-Laravel-React/actions)
[![License](https://img.shields.io/github/license/dawidolko/Weather-App-Laravel-React)](https://github.com/dawidolko/Weather-App-Laravel-React/blob/main/LICENSE)
[![Stars](https://img.shields.io/github/stars/dawidolko/Weather-App-Laravel-React?style=social)](https://github.com/dawidolko/Weather-App-Laravel-React/stargazers)

## Overview

A modern weather forecast application combining Laravel backend with React frontend, providing real-time weather data, forecasts, and location-based climate information. This full-stack application integrates weather APIs to deliver accurate meteorological data with an intuitive user interface and interactive visualizations.

### Key Features

- 🌤️ **Current Weather** - Real-time temperature and conditions
- 📅 **Forecast** - Multi-day weather predictions
- 📍 **Location Search** - Find weather by city or coordinates
- 📊 **Weather Charts** - Visual temperature and precipitation data
- 🌍 **Multiple Locations** - Save favorite cities
- 🔔 **Weather Alerts** - Severe weather notifications
- 📱 **Responsive Design** - Mobile-optimized interface
- 🎨 **Dynamic UI** - Weather-based theme changes

## Technology Stack

- **Laravel** - Backend PHP framework
- **React** - Frontend JavaScript library
- **MySQL** - Database management
- **Axios** - HTTP client
- **Weather API** - External weather data service
- **Chart.js** - Data visualization
- **Tailwind CSS** - Utility-first styling

## Project Structure

```
Weather-App-Laravel-React/
├── app/
│   ├── Http/
│   ├── Models/
│   └── Services/
├── resources/
│   ├── js/
│   │   ├── components/
│   │   └── pages/
│   └── views/
├── database/
├── routes/
└── README.md
```

## Quick Start

```bash
# Clone repository
git clone https://github.com/dawidolko/Weather-App-Laravel-React.git

# Navigate to project
cd Weather-App-Laravel-React

# Install PHP dependencies
composer install

# Install JavaScript dependencies
npm install

# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate

# Run migrations
php artisan migrate

# Compile assets
npm run dev

# Start development server
php artisan serve
```

## Author

**Dawid Olko**
- GitHub: https://github.com/dawidolko

## License

This project is licensed under the MIT License - see the LICENSE file for details.