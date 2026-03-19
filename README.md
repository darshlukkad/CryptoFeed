# React Native Expo News App

A simple React Native news app built with Expo that fetches and displays cryptocurrency-related articles using the [NewsAPI](https://newsapi.org/).

## Overview

This app:

- Loads a list of cryptocurrency news articles from NewsAPI.
- Displays each article in a card layout with title, image, description, and publish date.
- Opens the full article in the device browser when a card is tapped.

## Tech Stack

- React Native (Expo)
- React
- Axios
- React Native Paper

## Project Structure

```
.
|- App.js
|- components/
|  |- AppBar.js
|- screens/
|  |- HomeScreen/
|     |- index.js
|- app.json
|- babel.config.js
|- package.json
```

## Prerequisites

Before running the app, install:

- Node.js (LTS recommended)
- npm
- Expo CLI (optional, if you prefer global CLI usage)

## Installation

1. Install dependencies:

```bash
npm install
```

2. Start the Expo development server:

```bash
npm start
```

3. Run on a platform:

- Press `i` for iOS simulator (macOS)
- Press `a` for Android emulator/device
- Press `w` for web

Or run directly with scripts:

```bash
npm run ios
npm run android
npm run web
```

## NewsAPI Configuration

The app currently contains a placeholder API key in:

- `screens/HomeScreen/index.js`

Find this URL in `getArticles()`:

```js
https://newsapi.org/v2/everything?q=Cryptocurrency&from=2021-09-08&sortBy=popularity&apiKey=API_KEY
```

Replace `API_KEY` with your real key from NewsAPI.

Example:

```js
apiKey=your_real_newsapi_key
```

Without a valid key, requests will fail and articles will not load.

## Available Scripts

- `npm start`: Start Expo dev server
- `npm run android`: Start Expo and open Android
- `npm run ios`: Start Expo and open iOS
- `npm run web`: Start Expo and open Web
- `npm run eject`: Eject from Expo managed workflow

## Notes

- This project uses older Expo/React Native versions (`expo@~42`, `react@16.13.1`).
- If you encounter dependency issues on modern environments, consider upgrading Expo SDK and related packages.

## License

This project is licensed under the terms in the `LICENSE` file.
