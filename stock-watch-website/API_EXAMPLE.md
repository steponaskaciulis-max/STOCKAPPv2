# API Integration Guide

This document shows example API responses that your Render service should return.

## Example API Response Formats

### Stock Data Endpoint

**Request:**
```
GET https://your-render-app.onrender.com/api/stock/AAPL
```

**Expected Response:**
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
  "chartData": [175.2, 175.5, 176.1, 175.8, 176.5, 175.9, 176.2, 175.6, 175.4, 175.8]
}
```

### Company Search Endpoint

**Request:**
```
GET https://your-render-app.onrender.com/api/search?q=Apple
```

**Expected Response:**
```json
{
  "ticker": "AAPL",
  "symbol": "AAPL",
  "name": "Apple Inc."
}
```

## Field Mapping

The application will use the following fields (in order of preference):

| Application Field | API Field Options |
|------------------|-------------------|
| Ticker | `symbol`, `ticker` |
| Sector | `sector` |
| Price | `price`, `regularMarketPrice` |
| 1D% | `change1D`, `regularMarketChangePercent` |
| 1W% | `change1W` |
| 1M% | `change1M` |
| P/E | `peRatio`, `trailingPE` |
| PEG | `pegRatio` |
| EPS | `eps`, `trailingEps` |
| DIV % | `dividendYield`, `dividendRate` |
| 52W High | `fiftyTwoWeekHigh` |
| Delta 52W | `delta52W` (calculated if not provided) |
| Chart Data | `chartData` (array of numbers) |

## CORS Configuration

Make sure your Render API has CORS enabled. Example headers:

```
Access-Control-Allow-Origin: *
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type
```

## Error Handling

If the API returns an error (4xx or 5xx), the application will:
1. Log the error to console
2. Show an alert to the user
3. Fall back to mock data for development (if API is unavailable)

## Testing Without API

The application includes mock data generation for testing. If the API is unavailable, it will automatically use mock data so you can test all features.

