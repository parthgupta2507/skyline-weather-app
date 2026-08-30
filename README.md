# Skyline — Live Weather Application

> A lightweight, real-time web application featuring dynamic HTML5 canvas background skies, location auto-detection, and comprehensive multi-day meteorological forecasts.

[![Live Demo]: https://parthgupta2507.github.io/skyline-weather-app/

---

## Live Demo
🔗 **Try the App Live:** [https://your-live-demo-link.vercel.app](https://parthgupta2507.github.io/skyline-weather-app/)

*(Replace the link above with your actual deployed URL on GitHub Pages, Vercel, or Netlify)*

---

## Overview
**Skyline** is a modern, responsive weather application built to deliver real-time meteorological metrics wrapped in a cinematic interface. It features an atmospheric HTML5 canvas background that dynamically renders real-time weather effects—such as ambient sun or moon glows, moving cloud layers, rainfall with splash physics, snowfall, and animated lightning during storms—tailored directly to current local conditions.

---

## Problem Statement
Traditional weather applications often suffer from cluttered interfaces, heavy frameworks, or static backgrounds that fail to convey real-time atmospheric conditions visually. **Skyline** addresses this by offering a zero-dependency, single-file frontend that seamlessly combines real-time data fetching with an immersive, canvas-rendered visual representation of the sky.

---

## Dataset
The application relies on API endpoints provided by **Open-Meteo**:
* **Geocoding API (`geocoding-api.open-meteo.com`)**: Converts search strings into geographic coordinates (latitude, longitude)[cite: 1].
* **Forecast API (`api.open-meteo.com`)**: Retrieves real-time current conditions, hourly forecasts (next 24 hours), and daily outlooks (7-day range) using WMO weather code standards[cite: 1].

---

## Tools and Technologies
* **Languages**: HTML5, CSS3, JavaScript (ES6+)[cite: 1]
* **APIs**: Open-Meteo Forecast & Geocoding API, Browser Geolocation API[cite: 1]
* **Typography**: Google Fonts (*Fraunces*, *Inter*, *JetBrains Mono*)[cite: 1]
* **Rendering**: HTML5 Canvas 2D Context for dynamic weather animations[cite: 1]

---

## Methods
* **WMO Code Mapping**: Translates World Meteorological Organization (WMO) numerical weather codes into human-readable labels and dynamic canvas scene identifiers[cite: 1].
* **HTML5 Canvas Animation Loop**: Uses `requestAnimationFrame` to animate particles (rain, snow, stars, cloud vectors, light orbs, lightning) in real-time[cite: 1].
* **Asynchronous Fetch & State Management**: Handles asynchronous data fetching for geocoding and forecasts while managing state for temperature unit toggling (°C / °F) and search history[cite: 1].
* **Debounced Search**: Features built-in debouncing on the search input for location autocomplete[cite: 1].

---

## Key Insights
* **Glassmorphism UI**: Uses CSS backdrop filters and translucent borders to maintain readability across light and dark background scenes[cite: 1].
* **Adaptive Scene Rendering**: Dynamically adjusts palette colors, celestial positions, and particle densities based on whether it is daytime or nighttime[cite: 1].
* **Zero Dependencies**: Entirely built with vanilla web technologies, eliminating external framework overhead or build tool prerequisites[cite: 1].

---

## Dashboard / Model / Output
The user interface displays:
* **Hero Section**: Primary location, current temperature, condition status, high/low ranges, and last updated time[cite: 1].
* **24-Hour Forecast**: Horizontal scrolling strip showing hourly temperature variations and precipitation probabilities[cite: 1].
* **7-Day Outlook**: Daily weather breakdown featuring high/low temperature distribution bars[cite: 1].
* **Detailed Conditions Grid**: Metrics for humidity, wind speed & direction, surface pressure, UV index, sunrise, and sunset[cite: 1].

---

## How to Run this project?

### Option 1: Live Web Link
Visit the deployed application instantly at [https://your-live-demo-link.vercel.app](https://your-live-demo-link.vercel.app).

### Option 2: Direct Execution
1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari)[cite: 1].

### Option 3: Local Web Server
1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/skyline-weather.git](https://github.com/your-username/skyline-weather.git)
   cd skyline-weather
