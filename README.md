# Weather App

A clean, responsive web application built with HTML, CSS, and JavaScript that fetches and displays real-time weather data for any city or your current location using the OpenWeatherMap API. Built as **Task 5** during the **Prodigy InfoTech** internship.

## Features

- **Search by City Name:** Look up current weather conditions for any city worldwide.
- **Current Location Support:** Automatically fetch local weather using the browser's Geolocation API (`Use My Location`).
- **Real-Time Weather Details:** Displays:
  - City & Country code
  - Temperature (°C)
  - Feels Like temperature (°C)
  - Weather condition description
  - Humidity (%)
  - Wind speed (m/s)
- **Input & Error Handling:** Alerts on empty searches or geolocation failures and shows a clear message when a city is not found.
- **Minimal UI:** Centered translucent card layout with a soft gradient background.

## Tech Stack

- **HTML5** — Page structure and semantic controls
- **CSS3** — Gradient background, flexbox centering, and card styling
- **JavaScript (ES6+)** — Fetch API, DOM manipulation, and Geolocation API
- **OpenWeatherMap API** — Current Weather Data (`units=metric`)

## Project Structure

```text
Weather-App/
├── README.md
└── weather-app/
    ├── index.html   # App markup and UI elements
    ├── style.css    # Styling and layout
    └── script.js    # Weather API calls, geolocation, and DOM updates
```

## Getting Started

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Mathan-1002/Weather-App.git
   cd Weather-App
   ```

2. **Open the application:**
   - Open `weather-app/index.html` directly in your web browser, **or**
   - Serve the `weather-app` directory using a local server (e.g., VS Code **Live Server**).
   > **Note:** Browser Geolocation (`Use My Location`) works most reliably when served over `http://localhost` or `https://`.

3. **API Key Configuration (Optional):**
   - The app uses the OpenWeatherMap API configured in `weather-app/script.js` (`apiKey`).
   - If you want to use your own key, get a free key from [OpenWeatherMap](https://openweathermap.org/api) and replace the `apiKey` value in `weather-app/script.js`.
