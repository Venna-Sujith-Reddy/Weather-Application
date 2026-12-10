# Weather Application

A React weather app: search for a city (autocomplete via the GeoDB Cities API), then see current conditions and a
forecast from OpenWeatherMap. The app also includes a couple of small public-API widgets (cat facts, age prediction),
a navbar with About and Login pages, and Material UI components.

![React](https://img.shields.io/badge/React-18-61dafb) ![MUI](https://img.shields.io/badge/MUI-5-blue)

## Run locally

```bash
cd weatherapp
npm install
cp .env.example .env.local   # add your own keys (free tiers are enough)
npm start                    # http://localhost:3000
```

| Variable | Where to get it |
|---|---|
| `REACT_APP_OPENWEATHER_API_KEY` | https://openweathermap.org/api |
| `REACT_APP_RAPIDAPI_KEY` | https://rapidapi.com/wirefreethought/api/geodb-cities |

Keys are read from environment variables and are not stored in the repo.

## Structure

```
weatherapp/src/
  api.js                     API URLs and env-based credentials
  components/Weather.js      fetches current weather + forecast for the selected city
  components/search/         city search with async autocomplete
  components/current-weather/
  components/NavBar/         navbar, About, Login pages
  components/{CatFact,PredictAge}.js
```

## Note on credentials

Earlier commits of this repository contained API keys. They now live in environment variables, and the old keys
should be considered compromised and rotated.
