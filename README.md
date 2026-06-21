## Weather Observatory — World Weather Forecast Platform
Weather Observatory is a modern, real-time weather application that allows users to search any city in the world and instantly view current weather conditions, hourly forecasts, and 7-day outlooks. Built using React and TypeScript, the application delivers a clean, responsive experience with no API keys required — powered entirely by free public weather services. Designed with both usability and visual quality in mind, it offers a polished interface suitable for everyday personal use.

## Key Features
Global City Search
Instant city search with autocomplete suggestions powered by OpenStreetMap Nominatim, covering every city and town in the world with results displayed in real time as you type.
Current Weather Conditions
Displays live temperature, feels-like temperature, weather description, local time, and date for the selected city, updated automatically on each search.
Detailed Weather Statistics
At-a-glance view of key atmospheric data including humidity, wind speed and direction, atmospheric pressure, and visibility — presented in elegant stat cards.
7-Day Forecast
A full week of daily forecasts showing minimum and maximum temperatures, weather condition icons, and precipitation probability for each day.
24-Hour Hourly Forecast
Scrollable horizontal strip showing temperature and weather conditions for every hour of the next 24 hours.
Unit Toggle
Seamless switching between Celsius and Fahrenheit without re-fetching data, with the preference remembered across sessions.
Dark Mode Support
Full light and dark mode with a one-click toggle, adapting every UI element for comfortable use in any lighting condition.
Persistent City Memory
The last searched city is saved to local storage and automatically reloaded on the next visit, so users always return to their city.

## Technical Stack
Frontend
React 19 and TypeScript for a fully type-safe, component-driven user interface.
Styling
Tailwind CSS v4 with a custom atmospheric blue design system, supporting both light and dark themes.
Weather Data
Open-Meteo API — a free, open-source weather API providing current conditions, hourly, and daily forecasts with no API key required.
Geocoding
OpenStreetMap Nominatim API for converting city names to coordinates, supporting global city search in any language.
State Management
TanStack React Query for efficient server state management, caching, and loading states.
Routing
Wouter for lightweight client-side routing.
Icons
Lucide React for consistent, scalable weather and UI icons throughout the interface.
Build Tool
Vite for fast development and optimized production builds.

## Live Demo
🌐 https://myweather-app90.netlify.app/

## Author
Ibrahim Fayyad 📍 Germany 💼 GitHub: https://github.com/ibrahimf90
