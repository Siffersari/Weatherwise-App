# Weatherwise: bilingual weather dashboard

A small React and TypeScript dashboard that shows current weather for Nairobi in **English or Swahili**, using the OpenWeatherMap API.

**Status:** personal learning project (2024). Small, working, and not maintained as a product.

I built it to practise three things: localisation that is a real switch rather than a translation layer bolted on afterwards, fetching and displaying third-party API data, and a responsive layout with a tested sidebar.

## What it does

- Shows current temperature, humidity and wind speed for Nairobi.
- Switches between English and Swahili at runtime from the header's language button. Language state lives in `src/context/LanguageContext.js` (`toggleLanguage`). Every string comes from `src/locales/en.json` or `src/locales/sw.json`, rendered with `react-intl`.
- Works on phone, tablet and desktop. The sidebar becomes an overlay on small screens.

## Run it locally

Requirements: Node.js 18+ and a free OpenWeatherMap API key (https://openweathermap.org/appid).

```bash
git clone https://github.com/Siffersari/Weatherwise-App.git
cd Weatherwise-App
npm install
echo "REACT_APP_API_KEY=<your key>" > .env   # .env is git-ignored; never commit a real key
npm start                                     # http://localhost:3000
```

## Tests

```bash
npm test
```

`src/components/Layout/Sidebar/Sidebar.test.jsx` covers the sidebar's behaviour: it starts closed, opens and closes from the menu button, closes from the overlay and from the close button, locks page scroll while open, and releases the lock on unmount.

`src/App.test.tsx` is still the Create React App default test, which looks for a "learn react" link this app doesn't render.

## Stack

React · TypeScript · react-intl · axios · React Testing Library · Jest
