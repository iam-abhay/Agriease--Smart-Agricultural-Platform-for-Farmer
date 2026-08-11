# Weather Widget Setup Guide

## Issues Fixed
1. **Invalid API Key**: The hardcoded weather API key was incomplete/invalid
2. **Hardcoded Credentials**: API key is now moved to environment variables (security best practice)
3. **Poor Error Handling**: Added detailed error messages to help diagnose issues
4. **DNS Resolution Errors**: Added better network error handling and timeouts

## What You Need To Do

### Step 1: Get a WeatherAPI Key
1. Go to https://www.weatherapi.com/signup.aspx
2. Sign up for a **FREE** account
3. Copy your API key from the dashboard
4. The free tier includes:
   - 1 million calls/month (unlimited for hobby projects)
   - Current weather data
   - Air quality data
   - Location support worldwide

### Step 2: Add API Key to .env
Edit `Agriease/frontend/.env` and replace:
```
VITE_WEATHER_API_KEY=your_weatherapi_key_here
```
with your actual API key from WeatherAPI.

Example:
```
VITE_WEATHER_API_KEY=abc123def456ghi789jkl012
```

### Step 3: Restart Development Server
```bash
cd Agriease/frontend
npm run dev
```

## How It Works Now

### Weather Fetching
- Loads API key from `.env` file (secure & configurable)
- Validates API key exists before making requests
- Has 10-second timeout to prevent hanging
- Better error messages for common issues:
  - Invalid location
  - Invalid API key
  - Network connectivity issues
  - Request timeouts

### Location Detection
- First tries GPS (requires permission)
- Falls back to IP-based location if GPS denied
- Falls back to IP-based if GPS unavailable
- Falls back to "Jalna" if all else fails

## Troubleshooting

### Error: "API key not configured"
→ Make sure you added `VITE_WEATHER_API_KEY` to `.env` file and restarted dev server

### Error: "Invalid location"
→ The city name is not recognized. Try using coordinates or a different city name

### Error: "Network connectivity issue"
→ Check your internet connection

### Error: "Invalid API key"
→ Your API key might be expired or incorrect. Get a new one from weatherapi.com

### Still seeing "403 Forbidden"?
→ Wait a few moments (API rate limiting) or verify your API key is correct

## Files Modified
- `Agriease/frontend/src/services/weatherService.js` - Improved error handling & env variables
- `Agriease/frontend/src/components/WeatherWidget.jsx` - Better error messages & fallback handling
- `Agriease/frontend/.env` - Added VITE_WEATHER_API_KEY
- `Agriease/frontend/.env.example` - Added documentation
