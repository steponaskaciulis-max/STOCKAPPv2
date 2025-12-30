# 📈 Stock Watch Website

A modern, interactive stock tracking website with personalized watchlists, real-time data, and detailed stock analytics.

![Stock Watch](https://img.shields.io/badge/Status-Live-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

## ✨ Features

- 🏠 **Welcoming Homepage** - Beautiful landing page with feature highlights
- 📊 **Custom Watchlists** - Create and manage multiple stock watchlists
- 🔍 **Stock Search** - Search stocks by ticker symbol or company name
- 📈 **Interactive Charts** - Spark graphs for quick overview and detailed interactive charts
- 📋 **Comprehensive Metrics** - View sector, price, 1D%, 1W%, 1M%, P/E, PEG, EPS, DIV %, 52W High, and Delta from 52W
- 💾 **Local Storage** - All watchlists are saved locally in your browser

## 🚀 Quick Start

### Option 1: Direct Open
Simply open `index.html` in your web browser. No build process required!

### Option 2: Local Server
For local development with a server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000`

## ⚙️ API Configuration

The API is currently configured to use:
```javascript
const API_BASE_URL = 'https://stockapp-kym2.onrender.com';
```

To update the API endpoint, edit `app.js` and modify the `API_BASE_URL` constant.

## 📡 API Endpoints Required

Your Render API should provide the following endpoints:

#### Get Stock Data
```
GET /stock/:ticker
```

**Response Format:**
```json
{
  "symbol": "AAPL",
  "sector": "Technology",
  "price": 175.50,
  "regularMarketPrice": 175.50,
  "change1D": 2.5,
  "regularMarketChangePercent": 2.5,
  "change1W": 5.2,
  "change1M": -3.1,
  "peRatio": 28.5,
  "trailingPE": 28.5,
  "pegRatio": 1.8,
  "eps": 6.15,
  "trailingEps": 6.15,
  "dividendYield": 0.5,
  "dividendRate": 0.5,
  "fiftyTwoWeekHigh": 198.23,
  "delta52W": -11.5,
  "chartData": [175.2, 175.5, 176.1, 175.8, ...]
}
```

#### Search Company by Name
```
GET /search?q=companyname
```

**Response Format:**
```json
{
  "ticker": "AAPL",
  "symbol": "AAPL"
}
```

## 📖 Usage

1. **Create a Watchlist**: Click "Create Watchlist" button and enter a name
2. **Open Watchlist**: Click on any watchlist card to view its contents
3. **Add Stocks**: 
   - Search by ticker (e.g., AAPL, MSFT)
   - Or search by company name to find the ticker
4. **View Details**: Click on the spark graph next to any stock to see full details and interactive chart
5. **Remove Stocks**: Click "Remove" button to delete a stock from the watchlist

## Technologies Used

- **HTML5** - Structure
- **CSS3** - Modern styling with gradients and animations
- **JavaScript (ES6+)** - Application logic
- **Chart.js** - Interactive charts (loaded via CDN)
- **LocalStorage API** - Data persistence

## Browser Support

Works on all modern browsers:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## Notes

- The application uses mock data when the API is unavailable (for development/testing)
- All watchlist data is stored locally in your browser
- Make sure your Render API has CORS enabled to allow requests from your domain

## Customization

- Update colors in `styles.css` (search for `#667eea` for the primary color)
- Modify chart styles in the `renderInteractiveChart` function
- Adjust table columns in the `renderStockTable` function

## 📁 Project Structure

```
stock-watch-website/
├── index.html          # Main HTML file
├── styles.css          # All CSS styling
├── app.js              # Application logic
├── README.md           # This file
├── API_EXAMPLE.md      # API integration guide
├── PROJECT_STRUCTURE.md # Detailed structure
├── .gitignore          # Git ignore rules
└── LICENSE             # MIT License
```

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements!

