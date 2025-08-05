<template>
  <div class="container" :class="weatherBackground">
    <div class="app-container">
      <!-- App Header -->
      <header class="app-header">
        <h1 class="app-title">🌤️ Weather Forecast</h1>
        <p class="app-subtitle">
          Search for locations and get current weather conditions with daily
          forecasts
        </p>
      </header>

      <!-- Search Section -->
      <section class="search-section">
        <div class="search-container">
          <input
            v-model="searchQuery"
            @keyup.enter="searchLocations"
            @input="handleSearchInput"
            type="text"
            placeholder="Enter city name (e.g., Berlin, London, Tokyo)..."
            class="search-input"
          />
          <button
            @click="searchLocations"
            :disabled="isSearching || !searchQuery.trim()"
            class="search-button"
          >
            {{ isSearching ? "Searching..." : "Search" }}
          </button>
          <button
            @click="removeLocation"
            class="search-clear"
            :hidden="!isClearable"
          >
            {{ "Clear" }}
          </button>
        </div>

        <!-- Error Message -->
        <div v-if="error" class="error">
          {{ error }}
        </div>

        <!-- Location Results -->
        <div v-if="locations.length > 0" class="location-results">
          <div
            v-for="location in locations"
            :key="`${location.latitude}-${location.longitude}`"
            @click="selectLocation(location)"
            class="location-item"
          >
            <div class="location-name">{{ location.name }}</div>
            <div class="location-details">
              {{ location.country
              }}{{ location.admin1 ? `, ${location.admin1}` : "" }} ({{
                location.latitude.toFixed(2)
              }}, {{ location.longitude.toFixed(2) }})
            </div>
          </div>
        </div>

        <!-- No Results -->
        <div
          v-else-if="hasSearched && !isSearching && searchQuery.trim()"
          class="no-results"
        >
          No locations found for "{{ searchQuery }}". Try a different search
          term.
        </div>
      </section>

      <!-- Weather Section -->
      <section v-if="selectedLocation" class="weather-section">
        <!-- Current Weather -->
        <div v-if="currentWeather" class="current-weather">
          <div class="current-location">{{ selectedLocation.name }}</div>
          <div class="current-temp">
            {{ Math.round(currentWeather.temperature) }}°C
          </div>
          <div class="current-description">
            {{ currentWeather.description }}
          </div>

          <!-- Current Weather Details -->
          <div class="current-details">
            <div class="weather-stat">
              <span class="stat-icon">💧</span>
              <span class="stat-label">Humidity</span>
              <span class="stat-value"
                >{{ Math.round(currentWeather.humidity) }}%</span
              >
            </div>
            <div class="weather-stat">
              <span class="stat-icon">💨</span>
              <span class="stat-label">Wind</span>
              <span class="stat-value"
                >{{ Math.round(currentWeather.windSpeed) }} km/h</span
              >
            </div>
            <div class="weather-stat">
              <span class="stat-icon">🌧️</span>
              <span class="stat-label">Precipitation</span>
              <span class="stat-value"
                >{{ currentWeather.precipitation.toFixed(1) }} mm</span
              >
            </div>
            <div class="weather-stat">
              <span class="stat-icon">☔</span>
              <span class="stat-label">Rain Chance</span>
              <span class="stat-value"
                >{{
                  Math.round(currentWeather.precipitationProbability)
                }}%</span
              >
            </div>
          </div>
        </div>

        <!-- Loading State -->
        <div v-else-if="isLoadingWeather" class="loading">
          Loading weather data...
        </div>

        <!-- Forecast -->
        <div v-if="forecast.length > 0">
          <h2 style="margin-bottom: 20px; color: #333">7-Day Forecast</h2>
          <div class="forecast-grid">
            <div v-for="day in forecast" :key="day.date" class="forecast-card">
              <div class="forecast-date">{{ formatDate(day.date) }}</div>
              <div class="forecast-temp">
                <span class="temp-max">{{ Math.round(day.temperature) }}°</span>
                <span class="temp-min"
                  >{{ Math.round(day.temperatureMin) }}°</span
                >
              </div>
              <div class="forecast-description">{{ day.description }}</div>

              <!-- Forecast Details -->
              <div class="forecast-details">
                <div class="forecast-stat">
                  <span class="stat-icon">💧</span>
                  <span class="stat-value"
                    >{{ Math.round(day.precipitationProbability) }}%</span
                  >
                </div>
                <div class="forecast-stat">
                  <span class="stat-icon">🌧️</span>
                  <span class="stat-value"
                    >{{ day.precipitation.toFixed(1) }}mm</span
                  >
                </div>
                <div class="forecast-stat">
                  <span class="stat-icon">💨</span>
                  <span class="stat-value"
                    >{{ Math.round(day.windSpeed) }}km/h</span
                  >
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<script>
import axios from "axios";

export default {
  name: "App",
  data() {
    return {
      searchQuery: "",
      locations: [],
      selectedLocation: null,
      currentWeather: null,
      forecast: [],
      isSearching: false,
      isLoadingWeather: false,
      error: null,
      hasSearched: false,
      weatherBackground: "default",
      isClearable: false,
    };
  },
  methods: {
    async searchLocations() {
      if (!this.searchQuery.trim()) return;

      this.isSearching = true;
      this.error = null;
      this.hasSearched = true;

      try {
        const response = await axios.get(
          `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(
            this.searchQuery
          )}&count=10&language=en&format=json`
        );

        if (response.data.results) {
          this.locations = response.data.results;
          this.selectedLocation = null;
        } else {
          this.locations = [];
        }
      } catch (error) {
        console.error("Error searching locations:", error);
        this.error = "Failed to search locations. Please try again.";
        this.locations = [];
        this.selectedLocation = null;
      } finally {
        this.isSearching = false;
      }
    },

    handleSearchInput() {
      // Clear error when user starts typing
      if (this.error) {
        this.error = null;
      }
    },

    async selectLocation(location) {
      this.selectedLocation = location;
      this.locations = [];
      this.searchQuery = location.name;
      this.hasSearched = false;

      await this.fetchWeatherData(location);
    },

    async fetchWeatherData(location) {
      this.isLoadingWeather = true;
      this.error = null;

      try {
        // Get current date and 7 days from now
        const today = new Date();
        const endDate = new Date();
        endDate.setDate(today.getDate() + 7);

        const startDate = today.toISOString().split("T")[0];
        const endDateStr = endDate.toISOString().split("T")[0];

        const response = await axios.get(
          `https://api.open-meteo.com/v1/forecast?latitude=${location.latitude}&longitude=${location.longitude}&hourly=temperature_2m,weathercode,relativehumidity_2m,windspeed_10m,precipitation,precipitation_probability&daily=weathercode,temperature_2m_max,temperature_2m_min,precipitation_sum,precipitation_probability_max,windspeed_10m_max&timezone=auto&start_date=${startDate}&end_date=${endDateStr}`
        );

        const data = response.data;

        // Get current weather (first hour of today)
        if (data.hourly && data.hourly.time.length > 0) {
          const currentIndex = 0;
          const weatherCode = data.daily.weathercode[currentIndex];
          this.currentWeather = {
            temperature: data.hourly.temperature_2m[currentIndex],
            description: this.getWeatherDescription(weatherCode),
            humidity: data.hourly.relativehumidity_2m[currentIndex],
            windSpeed: data.hourly.windspeed_10m[currentIndex],
            precipitation: data.hourly.precipitation[currentIndex],
            precipitationProbability:
              data.hourly.precipitation_probability[currentIndex],
          };

          // Set weather background based on weather code
          this.setWeatherBackground(weatherCode);
        }

        // Process daily forecast
        if (data.daily && data.daily.time.length > 0) {
          this.forecast = data.daily.time.map((date, index) => ({
            date: date,
            temperature: data.daily.temperature_2m_max[index],
            temperatureMin: data.daily.temperature_2m_min[index],
            description: this.getWeatherDescription(
              data.daily.weathercode[index]
            ),
            precipitation: data.daily.precipitation_sum[index],
            precipitationProbability:
              data.daily.precipitation_probability_max[index],
            windSpeed: data.daily.windspeed_10m_max[index],
          }));

          this.isClearable = true;
        }
      } catch (error) {
        console.error("Error fetching weather data:", error);
        this.error = "Failed to fetch weather data. Please try again.";
      } finally {
        this.isLoadingWeather = false;
      }
    },

    async removeLocation() {
      this.selectedLocation = null;
      this.locations = [];
      this.searchQuery = "";
      this.hasSearched = false;
      this.isClearable = false;
      this.weatherBackground = "default";
    },

    getWeatherDescription(code) {
      const weatherCodes = {
        0: "Clear sky",
        1: "Mainly clear",
        2: "Partly cloudy",
        3: "Overcast",
        45: "Foggy",
        48: "Depositing rime fog",
        51: "Light drizzle",
        53: "Moderate drizzle",
        55: "Dense drizzle",
        56: "Light freezing drizzle",
        57: "Dense freezing drizzle",
        61: "Slight rain",
        63: "Moderate rain",
        65: "Heavy rain",
        66: "Light freezing rain",
        67: "Heavy freezing rain",
        71: "Slight snow fall",
        73: "Moderate snow fall",
        75: "Heavy snow fall",
        77: "Snow grains",
        80: "Slight rain showers",
        81: "Moderate rain showers",
        82: "Violent rain showers",
        85: "Slight snow showers",
        86: "Heavy snow showers",
        95: "Thunderstorm",
        96: "Thunderstorm with slight hail",
        99: "Thunderstorm with heavy hail",
      };
      return weatherCodes[code] || "Unknown";
    },

    setWeatherBackground(weatherCode) {
      // Map weather codes to background classes
      if (weatherCode >= 0 && weatherCode <= 3) {
        // Clear to overcast skies
        this.weatherBackground = "clear-sky";
      } else if (weatherCode >= 45 && weatherCode <= 48) {
        // Foggy conditions
        this.weatherBackground = "foggy";
      } else if (weatherCode >= 51 && weatherCode <= 67) {
        // Rain and freezing rain
        this.weatherBackground = "rainy";
      } else if (weatherCode >= 71 && weatherCode <= 77) {
        // Snow conditions
        this.weatherBackground = "snowy";
      } else if (weatherCode >= 80 && weatherCode <= 86) {
        // Rain and snow showers
        this.weatherBackground = "showers";
      } else if (weatherCode >= 95 && weatherCode <= 99) {
        // Thunderstorm conditions
        this.weatherBackground = "stormy";
      } else {
        // Default background
        this.weatherBackground = "default";
      }
    },

    formatDate(dateString) {
      const date = new Date(dateString);
      const today = new Date();
      const tomorrow = new Date(today);
      tomorrow.setDate(today.getDate() + 1);

      if (date.toDateString() === today.toDateString()) {
        return "Today";
      } else if (date.toDateString() === tomorrow.toDateString()) {
        return "Tomorrow";
      } else {
        return date.toLocaleDateString("en-US", {
          weekday: "short",
          month: "short",
          day: "numeric",
        });
      }
    },
  },
};
</script>
