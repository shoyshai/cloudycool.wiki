# 🧠 Architecture

## Core Modules

- useWeather.ts → handles API + caching
- WeatherAnimations.tsx → visual layer
- WeatherAlerts.tsx → derived alerts
- Theme system → sunrise/sunset logic
- OfflineCache → localStorage fallback

## Data Flow

1. User input / geolocation
2. API fetch (OpenWeather)
3. Data normalization
4. UI rendering
5. Offline caching

## Offline Strategy

- Cache last successful API response
- Use cached data when offline
- Show offline indicator