# Weather Reporting Dashboard

A real-time, responsive **Weather Reporting Dashboard** built with **React.js**, **HTML5**, **CSS3**, **Axios**, **Recharts**, and the **OpenWeatherMap REST API**. Designed with a dark-blue glassmorphism interface, dynamic animated weather backgrounds, interactive analytics charts, and built-in **Demo Mode** sample data for instant testing.

## Features

- **City Search & Recent History**: Search any city worldwide and revisit up to 6 recent searches saved in `localStorage`.
- **Current Location Support**: One-click geolocation (`navigator.geolocation`) with permission handling.
- **Live Weather Metrics**: Displays real-time temperature, weather condition & icon, feels-like temperature, min/max temperature, humidity, wind speed, atmospheric pressure, visibility, and local sunrise/sunset times.
- **Hourly & 5-Day Forecasts**: Next 24 hours (3-hour intervals) and a 5-day daily summary.
- **Interactive Analytics Charts**: Switch between Temperature, Humidity, and Wind Speed trends using Recharts.
- **Unit Conversion**: Instant `°C` / `°F` toggle (automatically updates temperatures and wind speed units).
- **Dynamic Weather Backgrounds**: Animated atmosphere layers that adapt to Clear, Clouds, Rain, Thunderstorm, Snow, and Mist conditions.
- **Error Handling & Loading States**: Animated loader and clear error messages for invalid cities (`404`), invalid API keys (`401`), rate limits (`429`), and network failures.
- **Built-in Demo Mode**: Works immediately with realistic sample data (`src/data/sampleWeatherData.js`) when no API key is configured.

## Project Folder Structure

```text
Weather-Reporting-Dashboard/
├── public/
│   └── weather-favicon.svg
├── src/
│   ├── components/
│   │   ├── SearchBar.jsx
│   │   ├── WeatherCard.jsx
│   │   ├── Forecast.jsx
│   │   └── WeatherChart.jsx
│   ├── data/
│   │   └── sampleWeatherData.js
│   ├── services/
│   │   └── weatherApi.js
│   ├── App.jsx
│   ├── App.css
│   └── main.jsx
├── .env.example
├── .gitignore
├── index.html
├── package.json
└── README.md
```

## How to Obtain an OpenWeatherMap API Key

1. Visit [https://openweathermap.org/](https://openweathermap.org/) and create a free account.
2. Open your account menu and navigate to **My API keys**.
3. Generate a new API key (or copy your default key).
4. Note: Newly created OpenWeatherMap keys can take **15 minutes to 2 hours** to activate.

## VS Code Setup & Installation Commands

1. **Extract** `Weather-Reporting-Dashboard.zip` and open the `Weather-Reporting-Dashboard` folder in **VS Code**.
2. Open the integrated terminal in VS Code (`Ctrl + ~` or `Terminal > New Terminal`).
3. Install dependencies:
   ```bash
   npm install
   ```
4. Configure your environment variable:
   ```bash
   cp .env.example .env
   ```
   *(On Windows PowerShell, use `copy .env.example .env`)*
5. Open `.env` and paste your OpenWeatherMap API key:
   ```env
   VITE_OPENWEATHER_API_KEY=your_actual_api_key_here
   ```
   > Never commit `.env` to GitHub. It is already listed in `.gitignore`.

## Running the Application

Start the local development server:

```bash
npm run dev
```

Open the URL shown in the terminal (usually `http://localhost:5173`).

To create a production build:

```bash
npm run build
```

## Testing with Sample Data

If `.env` is not configured yet, the dashboard automatically runs in **Demo Data** mode using `src/data/sampleWeatherData.js`. Try searching **Vijayawada**, **London**, **Tokyo**, or **New York**, or test error handling by searching `invalidcity`.
