# Weather Dashboard 🌤️

<div align="center">

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![OpenWeatherMap](https://img.shields.io/badge/OpenWeatherMap_API-EB6E4B?style=for-the-badge&logo=openweathermap&logoColor=white)

**Real-time weather app with beautiful UI and location-based forecasts**

</div>

---

## ✨ Features

- 📍 **Location Detection** — Auto-detect your current location
- 🔍 **City Search** — Search weather for any city worldwide
- 🌡️ **Current Weather** — Temperature, humidity, wind speed, pressure
- 📅 **5-Day Forecast** — Daily weather predictions
- 🌅 **Sunrise & Sunset** — Daily sun times
- 🌈 **Weather Icons** — Animated icons for each condition
- 🌡️ **Unit Toggle** — Switch between Celsius and Fahrenheit
- 📱 **Responsive Design** — Works on all screen sizes
- 🎨 **Dynamic Backgrounds** — Background changes with weather condition

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **React** | UI framework |
| **OpenWeatherMap API** | Real-time weather data |
| **Axios** | API calls |
| **CSS3** | Styling & animations |

---

## ⚡ Quick Start

### 1. Get API Key
Sign up at [openweathermap.org](https://openweathermap.org/api) and get a free API key.

### 2. Setup
```bash
# Clone the repo
git clone https://github.com/PAVANRYADUVANSHI/weather-dashboard.git
cd weather-dashboard

# Install dependencies
npm install

# Create .env file
echo "REACT_APP_WEATHER_API_KEY=your_api_key_here" > .env

# Start the app
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📁 Project Structure

```
weather-dashboard/
└── src/
    ├── components/
    │   ├── SearchBar.js       # City search input
    │   ├── CurrentWeather.js  # Main weather card
    │   ├── Forecast.js        # 5-day forecast
    │   ├── WeatherDetails.js  # Humidity, wind, etc.
    │   └── WeatherIcon.js     # Animated icons
    ├── hooks/
    │   └── useWeather.js      # Custom weather hook
    ├── services/
    │   └── weatherApi.js      # OpenWeatherMap API calls
    └── App.js
```

---

## 🌍 API Used

**OpenWeatherMap API**
- Current Weather: `api.openweathermap.org/data/2.5/weather`
- 5-Day Forecast: `api.openweathermap.org/data/2.5/forecast`
- Free tier: 1,000 calls/day

---

## 👤 Author

**Pavan R Yadav**
- GitHub: [@PAVANRYADUVANSHI](https://github.com/PAVANRYADUVANSHI)
- Email: pavanryavdavkumsi25@gmail.com
