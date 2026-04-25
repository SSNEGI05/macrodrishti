# MacroDrishti 🇮🇳📊

**A free, open-source macro economic data terminal covering India, USA, and the World.**

*Macro = Macroeconomics | Drishti = Vision/Perspective (Sanskrit/Hindi)*

---

## What is MacroDrishti?

MacroDrishti is a web-based macro economic dashboard that brings together key economic indicators from India, the USA, and major global economies — all in one place, for free.

Think of it as a mini Bloomberg Terminal for macro data — dark-themed, interactive, and focused on the data points that actually matter for investment decisions.

### The Unique Angle: India-USA Connect

No free tool on the internet shows how the US economy directly impacts India. MacroDrishti has a dedicated **India-USA Connect** tab that visualizes:

- How Fed rate changes move the INR
- India CPI vs US CPI side by side
- FII flows vs S&P 500 correlation
- Nifty vs S&P 500 relative performance
- India-US 10Y yield spread

This is the tab that makes MacroDrishti different from everything else out there.

---

## What's Inside

| Tab | What It Shows |
|---|---|
| **India Macro** | RBI Repo Rate, CPI/WPI, GDP, Forex Reserves, INR/USD, FII/DII flows, Credit Growth |
| **USA Macro** | Fed Funds Rate, CPI/PCE, GDP, Unemployment, 10Y Yield, Yield Curve, Fed Balance Sheet |
| **World Snapshot** | GDP growth comparison (top 8), Inflation comparison, Current Account, Commodities |
| **India-USA Connect** | INR vs Fed Rate, CPI comparison, FII vs S&P, Nifty vs S&P, Yield Spread |
| **Markets** | Nifty 50, Sensex, S&P 500, Nasdaq, DXY, Gold, Crude, VIX |

---

## Tech Stack

| Layer | Tool |
|---|---|
| Framework | [Dash](https://dash.plotly.com/) by Plotly |
| Charts | Plotly (interactive, 2D) |
| Styling | Dash Bootstrap Components |
| Data Sources | FRED API, World Bank API, yfinance, RBI DBIE |
| Deployment | Hugging Face Spaces (free) |

---

## Data Sources (All Free)

- **FRED API** — US macro data (free key at [fred.stlouisfed.org](https://fred.stlouisfed.org))
- **World Bank API** — Global GDP, inflation, unemployment (no key needed)
- **yfinance** — Live market prices for Nifty, S&P, Gold, Oil, Forex (no key needed)
- **RBI DBIE** — India monetary data (CSV download)

---

## Setup

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/macrodrishti.git
cd macrodrishti

# Create virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Run the app
python app.py
```

Then open `http://127.0.0.1:8050` in your browser.

---

## Project Structure

```
macrodrishti/
├── app.py                  # Main Dash app entry point
├── requirements.txt        # All dependencies
├── assets/                 # CSS, fonts, images
├── data/                   # Cached data (Parquet/CSV)
├── pages/                  # One file per tab
│   ├── india.py
│   ├── usa.py
│   ├── world.py
│   ├── connect.py
│   └── markets.py
└── utils/                  # Data fetching functions
    ├── fred_api.py
    ├── world_bank.py
    ├── rbi_data.py
    └── yahoo_finance.py
```

---

## Who Built This

Built by a Senior Investment Analyst (CFA) based in Delhi who got tired of switching between 10 tabs to check macro data.

---

## License

MIT License — use it, fork it, improve it.