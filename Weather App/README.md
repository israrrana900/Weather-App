# 🌩️ Weather Terminal Advanced

A **cyberpunk-themed** real-time weather application built with pure HTML, CSS, and JavaScript. Features neon-green aesthetics, live weather data, 24-hour forecasts, geolocation, and temperature trend charts.

---

## 🌐 Live Preview

> After uploading to GitHub Pages, your app will be live at:
> `https://<your-github-username>.github.io/<repository-name>/`

---

## ✨ Features

- 🌡️ **Real-time Weather** — temperature, humidity, wind speed, air quality
- 📅 **24-Hour Forecast** — 3-hour interval data (8 time slots)
- 📍 **Geolocation** — auto-detect your location via browser
- 📈 **Temperature Chart** — interactive trend graph powered by Chart.js
- 🔁 **Unit Toggle** — switch between Celsius / Fahrenheit
- 🖥️ **Cyberpunk UI** — neon-green glitch-effect design
- 📱 **Fully Responsive** — works on mobile, tablet, and desktop

---

## 📁 Project Structure

```
Weather App/
│
├── weather.html          # Main application file (entire app in one file)
├── Weather App.pdf       # Project documentation & report
└── README.md             # This guide
```

---

## 🔑 API Key Setup

This app uses the **OpenWeatherMap API**. The API key is already included in the code (`weather.html`). If it stops working, get a free key:

1. Go to [https://openweathermap.org](https://openweathermap.org)
2. Sign up for a free account
3. Go to **API Keys** section → copy your key
4. Open `weather.html` → find this line:
   ```javascript
   const apiKey = '216b1ae4dc64b93cea1b9231129ed157';
   ```
5. Replace the key value with your new key

---

## 🚀 How to Upload to GitHub (Step-by-Step)

### ✅ STEP 1 — Create a GitHub Account
1. Go to [https://github.com](https://github.com)
2. Click **Sign Up** → create your free account
3. Verify your email address

---

### ✅ STEP 2 — Create a New Repository
1. After login, click the **"+"** icon (top-right corner) → **New repository**
2. Fill in the details:
   - **Repository name:** `weather-terminal-advanced` *(or any name)*
   - **Description:** `Cyberpunk Weather App using OpenWeather API`
   - **Visibility:** ✅ **Public** *(required for free GitHub Pages)*
   - Leave all checkboxes unchecked
3. Click **"Create repository"**

---

### ✅ STEP 3 — Upload Your Files

#### Method A — Drag & Drop (Easiest)
1. On your new repository page, click **"uploading an existing file"**
2. Drag and drop these files:
   - `weather.html`
   - `Weather App.pdf`
   - `README.md`
3. Scroll down → Write a commit message (e.g., `Initial upload`)
4. Click **"Commit changes"**

#### Method B — GitHub Desktop App
1. Download [GitHub Desktop](https://desktop.github.com/)
2. Sign in with your GitHub account
3. Clone your new repository to your computer
4. Copy all project files into the cloned folder
5. In GitHub Desktop → Click **"Commit to main"** → **"Push origin"**

---

### ✅ STEP 4 — Rename HTML File (Important!)

> ⚠️ GitHub Pages looks for a file named exactly `index.html` to show your site.

After uploading, rename the file on GitHub:
1. Click on `weather .html` in your repository
2. Click the **pencil icon** (Edit)
3. At the top, change the filename from `weather .html` to `index.html`
4. Scroll down → Click **"Commit changes"**

---

### ✅ STEP 5 — Enable GitHub Pages (Make it Live!)
1. Go to your repository → Click **"Settings"** tab
2. In the left sidebar → Click **"Pages"**
3. Under **"Branch"** → Select `main` → Select `/ (root)` → Click **Save**
4. Wait **1–2 minutes** ⏳
5. Refresh the page — you'll see:
   > ✅ *"Your site is live at https://your-username.github.io/weather-terminal-advanced/"*
6. Open that link — your Weather App is now **LIVE on the internet!** 🎉

> ⚠️ **Note:** Geolocation requires HTTPS. GitHub Pages provides HTTPS automatically, so it will work perfectly once deployed!

---

## 📲 How to Use the App

| Action | How |
|---|---|
| Search by City | Type city name → Press Enter or click [SEARCH] |
| Use Current Location | Click **[USE_MY_LOC]** → Allow browser permission |
| Switch Units | Use the dropdown → Select [CELSIUS] or [FAHRENHEIT] |
| View Forecast | Scroll down — 24hr forecast loads automatically |
| View Chart | Temperature trend chart appears below forecast |

---

## 🛠️ How to Customize

| What to Change | Where | How |
|---|---|---|
| API Key | `weather.html` | Find `const apiKey =` and replace value |
| App Title | `weather.html` | Find `[WEATHER_TERMINAL_ADVANCED]` in `<h1>` |
| Neon Color | `weather.html` | Find `--neon-green: #00ff00` in `:root` CSS |
| Background | `weather.html` | Find `--dark-bg: #0a0a0a` in `:root` CSS |
| Default Units | `weather.html` | Change `let units = 'metric'` to `'imperial'` |

---

## ⚠️ Known Issues & Solutions

| Issue | Cause | Solution |
|---|---|---|
| Geolocation not working | Running on HTTP (not HTTPS) | Use GitHub Pages (auto HTTPS) or `localhost` |
| Location permission denied | Browser blocked access | Allow location in browser settings |
| API error / No data | Invalid API key | Get a new free key from OpenWeatherMap |
| Chart not showing | No forecast data loaded | Search for a valid city first |

---

## 🧰 Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | App structure |
| CSS3 | Cyberpunk styling + animations |
| JavaScript (Vanilla) | Logic, API calls, interactivity |
| Chart.js (CDN) | Temperature trend line chart |
| OpenWeatherMap API | Live weather + forecast + air quality data |
| Browser Geolocation API | Auto-detect user location |

---

## 📞 Contact

**Rana Israr**
- 📧 Email: israrrana900@gmail.com
- 💼 Role: Data Scientist & AI Engineer
- 🏢 Organization: CodexCrafters

---

## 📄 License

This project is open source and free to use for personal and educational purposes.

---

> Made with ❤️ and ☕ by Rana Israr
