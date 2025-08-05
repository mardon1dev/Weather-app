# Weather Forecast Application

A modern Vue.js application that allows users to search for locations and display current weather conditions along with a 7-day forecast.

## Features

- 🌍 **Location Search**: Search for cities worldwide using the Open-Meteo Geocoding API
- 🌤️ **Current Weather**: Display current temperature and weather conditions
- 📅 **7-Day Forecast**: View daily weather forecasts with temperature and descriptions
- 🕐 **Timezone Support**: Automatic timezone conversion to user's local time
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile devices
- 🎨 **Modern UI**: Beautiful gradient design with smooth animations

## Technologies Used

- **Vue.js 3**: Progressive JavaScript framework
- **Vite**: Fast build tool and development server
- **Axios**: HTTP client for API requests
- **Open-Meteo APIs**: Free weather and geocoding APIs

## APIs Used

- **Geocoding API**: `https://geocoding-api.open-meteo.com/v1/search` - For location search
- **Weather API**: `https://api.open-meteo.com/v1/forecast` - For weather data

## Installation

1. **Clone or download the project files**

2. **Install dependencies**:

   ```bash
   npm install
   ```

3. **Start the development server**:

   ```bash
   npm run dev
   ```

4. **Open your browser** and navigate to `http://localhost:3000`

## Usage

1. **Search for a location**: Enter a city name in the search box (e.g., "Berlin", "London", "Tokyo")
2. **Select a location**: Click on one of the search results
3. **View weather**: The app will display current weather and a 7-day forecast
4. **Explore**: Try different cities to see weather around the world!

## Project Structure

```
weather-app/
├── src/
│   ├── App.vue          # Main application component
│   ├── main.js          # Vue app entry point
│   └── style.css        # Global styles
├── index.html           # HTML template
├── package.json         # Dependencies and scripts
├── vite.config.js       # Vite configuration
└── README.md           # This file
```

## Key Features Implementation

### Location Search

- Uses Open-Meteo Geocoding API to search for cities
- Displays location name, country, and coordinates
- Handles search errors gracefully

### Weather Data

- Fetches current weather and 7-day forecast
- Converts weather codes to human-readable descriptions
- Automatically adjusts to user's timezone

### User Experience

- Loading states for better feedback
- Error handling with user-friendly messages
- Responsive design for all screen sizes
- Smooth animations and hover effects

## Weather Codes

The application converts numeric weather codes to descriptive text:

- 0-3: Clear to overcast skies
- 45-48: Fog conditions
- 51-67: Rain and freezing rain
- 71-77: Snow conditions
- 80-86: Rain and snow showers
- 95-99: Thunderstorm conditions

## Development

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

### Customization

You can easily customize the application by:

- Modifying the CSS in `src/style.css`
- Adding new weather parameters in the API calls
- Extending the forecast period
- Adding more weather details (humidity, wind, etc.)

## Browser Support

This application works in all modern browsers that support:

- ES6+ JavaScript features
- CSS Grid and Flexbox
- Fetch API (via Axios)

## License

This project is open source and available under the MIT License.

## Credits

- Weather data provided by [Open-Meteo](https://open-meteo.com/)
- Built with [Vue.js](https://vuejs.org/) and [Vite](https://vitejs.dev/)
