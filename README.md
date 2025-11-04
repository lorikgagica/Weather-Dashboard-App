# 🌤️ Weather Dashboard (Flask + OpenWeatherMap)

A simple web application to check the current weather for any city, styled for easy use and clarity. Enter a city and instantly get the latest temperature, description, humidity, and wind speed — served via Flask and OpenWeatherMap.

---

## ✨ Features

- **Enter any city name** to get live weather
- **Shows**:
  - Temperature
  - Weather Description
  - Humidity
  - Wind Speed
- **Modern clean UI** (HTML/CSS)
- **Powered by Flask backend**
- **Real-time data from OpenWeatherMap API**

---

## 🚀 How to Run

1. **Install Python** (Python 3)
2. **Install required libraries:**
    ```
    pip install flask requests
    ```
3. **Get a free API key** from [OpenWeatherMap](https://openweathermap.org/appid)
   - Edit `app.py` and replace `APIKEY = "...your_key..."` with your actual key
4. **Place `app.py` and `index.html` in your project folder**
5. **Run Flask server:**
    ```
    python app.py
    ```
6. **Go to [http://127.0.0.1:5000](http://127.0.0.1:5000)** in your browser

---

## 🧑‍💻 Usage

- Enter a city name in the input box
- Click "Get Weather"
- View a card with temperature, description, humidity, and wind speed for that city

---

## 🗂️ How It Works

- `index.html` presents the weather form and results
- `app.py` handles user input, calls OpenWeatherMap API, and renders the result
- Data is shown on a styled weather card
- All logic runs locally; you can extend for more features!

---

## 📄 License

MIT License — free for learning, teaching, and tinkering!

---

A clean Python + Flask beginner project for exploring web APIs and dynamic pages!
