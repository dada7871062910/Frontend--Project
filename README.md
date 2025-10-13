body {
  font-family: "Segoe UI", Arial, sans-serif;
  background: linear-gradient(to right, e0f7fa, fff);
  text-align: center;
  margin: 0;
  padding: 0;
}

.app {
  padding: 20px;
}

.search {
  margin: 20px auto;
}

input {
  padding: 10px;
  width: 200px;
  font-size: 16px;
}

button {
  padding: 10px 16px;
  margin-left: 8px;
  font-size: 16px;
  background-color: #007bff;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}

button:hover {
  background-color: #0056b3;
}

.card {
  background-color: #ffffff;
  border-radius: 12px;
  width: 300px;
  margin: 20px auto;
  padding: 16px;
  box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
}

.chart {
  margin-top: 30px;
  display: flex;
  flex-direction: column;
  align-items: center;
} Frontend--Project



import React from "react";
import { LineChart, Line, XAxis, YAxis, Tooltip, CartesianGrid } from "recharts";

const ForecastChart = ({ data }) => {
  const chartData = data.map((item) => ({
    time: item.dt_txt.split(" ")[1].slice(0, 5),
    temp: item.main.temp,
  }));

  return (
    <div className="chart">
      <h3>Next 24 Hours Forecast</h3>
      <LineChart width={600} height={300} data={chartData}>
        <CartesianGrid stroke="#ccc" />
        <XAxis dataKey="time" />
        <YAxis />
        <Tooltip />
        <Line type="monotone" dataKey="temp" stroke="#007bff" />
      </LineChart>
    </div>
  );
};

export default ForecastChart;



import React from "react";

const WeatherCard = ({ data }) => {
  const { name, main, weather, wind } = data;
  return (
    <div className="card">
      <h2>{name}</h2>
      <h3>{weather[0].main}</h3>
      <img
        src={`https://openweathermap.org/img/wn/${weather[0].icon}@2x.png`}
        alt="icon"
      />
      <p>🌡️ Temperature: {main.temp}°C</p>
      <p>💧 Humidity: {main.humidity}%</p>
      <p>🌬️ Wind: {wind.speed} m/s</p>
    </div>
  );
};

export default WeatherCard;


import React, { useState } from "react";
import axios from "axios";
import WeatherCard from "./WeatherCard";
import ForecastChart from "./ForecastChart";
import "./App.css";

function App() {
  const [city, setCity] = useState("");
  const [weather, setWeather] = useState(null);
  const [forecast, setForecast] = useState(null);

  const API_KEY = "YOUR_API_KEY"; // replace with your OpenWeatherMap API key

  const fetchWeather = async () => {
    if (!city) return alert("Please enter a city name");
    try {
      const weatherRes = await axios.get(
        `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${API_KEY}&units=metric`
      );
      const forecastRes = await axios.get(
        `https://api.openweathermap.org/data/2.5/forecast?q=${city}&appid=${API_KEY}&units=metric`
      );
      setWeather(weatherRes.data);
      setForecast(forecastRes.data.list.slice(0, 8)); // next 24 hours
    } catch (err) {
      alert("City not found!");
    }
  };

  return (
    <div className="app">
      <h1>🌤️ Weather Dashboard</h1>
      <div className="search">
        <input
          type="text"
          placeholder="Enter city name"
          value={city}
          onChange={(e) => setCity(e.target.value)}
        />
        <button onClick={fetchWeather}>Get Weather</button>
      </div>

      {weather && <WeatherCard data={weather} />}
      {forecast && <ForecastChart data={forecast} />}
    </div>
  );
}

export default App;



<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <title>Weather Dashboard — Demo Walkthrough</title>
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <style>
    body { font-family: system-ui, -apple-system, Roboto, "Segoe UI", Arial; margin: 24px; color:#111; }
    header { margin-bottom: 18px; }
    .step { margin: 18px 0; padding: 12px; border-radius: 8px; background:#f7f7fb; }
    img.sshot { max-width: 600px; display:block; margin-top:8px; border:1px solid #ddd; }
    code { background:#eee; padding:2px 6px; border-radius:4px; }
  </style>
</head>
<body>
  <header>
    <h1>Weather Dashboard — Demo Walkthrough</h1>
    <p>Open this file locally or host in <code>docs/</code> to present the demo during evaluation.</p>
  </header>

  <section class="step">
    <h2>Step 1 — Landing & Search</h2>
    <ol>
      <li>Open the app. The landing page shows a search bar.</li>
      <li>Type a city name and press Enter.</li>
    </ol>
    <img class="sshot" src="./screenshots/01-landing.png" alt="Landing screenshot">
  </section>

  <section class="step">
    <h2>Step 2 — Current Weather</h2>
    <p>Click a result to view current conditions: temperature, humidity, wind, and icon.</p>
    <img class="sshot" src="./screenshots/02-current-weather.png" alt="Current weather screenshot">
  </section>

  <section class="step">
    <h2>Step 3 — Hourly & Daily Forecast</h2>
    <p>Scroll to view hourly chart and 7-day forecast.</p>
    <img class="sshot" src="./screenshots/03-hourly-daily.png" alt="Hourly and daily forecast screenshot">
  </section>

  <section class="step">
    <h2>Step 4 — Favorites & Settings</h2>
    <p>Save a city to Favorites and toggle units (Celsius/Fahrenheit) or theme (light/dark).</p>
    <img class="sshot" src="./screenshots/04-favorites.png" alt="Favorites screenshot">
  </section>

  <footer style="margin-top:24px; font-size:0.95em;">
    <strong>Notes for the demo:</strong>
    <ul>
      <li>Use network throttling in devtools to show loading states.</li>
      <li>Open console to display caching logs (if implemented).</li>
    </ul>
  </footer>
</body>
</html>

openapi: 3.0.3
info:
  title: Weather Dashboard Proxy API
  version: "1.0.0"
servers:
  - url: https://api.example.com
paths:
  /weather/current:
    get:
      summary: Get current weather by city
      parameters:
        - name: city
          in: query
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Current weather payload
          content:
            application/json:
              schema:
                type: object
                properties:
                  name: { type: string }
                  temp: { type: number }
                  humidity: { type: integer }
                  wind_speed: { type: number }
  /weather/forecast:
    get:
      summary: Get forecast (hourly/daily)
      parameters:
        - name: lat
          in: query
          schema: { type: number }
        - name: lon
          in: query
          schema: { type: number }
      responses:
        '200':
          description: Forecast JSON






