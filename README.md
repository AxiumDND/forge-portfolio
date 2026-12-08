# Forge Portfolio Tracker

A long-term investment portfolio tracker with a built-in buy/hold/sell signal engine. Built with Python and PyQt5.

## Status

The desktop app runs. From the repository root, `python main.py` opens a dark PyQt5 window that loads holdings, fetches live prices, shows GBP values, and computes buy/hold/sell signals.

Working:

- Holdings table loaded from `portfolio.json` (account, ticker, name, type, quantity)
- Live prices and one-year daily history via yfinance, including LSE quotes in pence (GBp) converted to GBP
- Portfolio values in GBP. GBP is treated as 1:1; USD and CAD use live FX rates
- Signals from RSI, MACD, and simple moving averages (20, 50, 200)
- Candlestick chart when a holding row is clicked
- CNN Fear & Greed gauge in the header
- Auto-refresh from `refresh_interval` in `config.json` (seconds; default 300)

Not wired up yet. The files or packages are in the tree, but the running app does not call them:

- PDF reports (`reports/report_builder.py`, `reportlab`)
- Desktop notifications (`plyer`)
- Logging setup (`utils/logger.py`)
- `config.json` keys `base_currency` and `theme` (display currency is hardcoded to GBP, and the theme is hardcoded dark)
- `ui/main_window.py` (the window class lives in `main.py`)
- `utils/currency.py` (the window converts currency in `main.py` instead)

## Features

- **Multi-asset support** — Track any symbol yfinance can quote (stocks, ETFs, crypto, and other instruments) in one dashboard.
- **Signal engine** — Buy, hold, and sell signals from RSI, MACD, and moving averages.
- **Currency conversion** — Holdings valued in GBP. USD and CAD use live FX rates; GBp prices are converted to pounds first.
- **Charts** — Candlestick charts with moving averages for the selected holding.
- **Fear & Greed** — CNN Fear & Greed index in the header.
- **Dark theme UI** — PyQt5 interface with a dark colour scheme.

## Getting Started

Requires Python 3.9 or newer and a graphical session (PyQt5). There are no command-line flags. The app reads `config.json` and `portfolio.json` from the current working directory, so run it from the repository root.

`portfolio.json` must exist and be valid JSON with an `accounts` object. Each account maps to a list of holdings with `ticker`, `name`, `type`, and `quantity`. If the file is missing or invalid, the window still opens and shows a load error. `config.json` is optional; if it cannot be read, the refresh interval stays at 300 seconds. Only `refresh_interval` is used.

```bash
# Clone the repo
git clone https://github.com/AxiumDND/forge-portfolio
cd forge-portfolio

# Create a virtual environment and install dependencies
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

# Run the app (from the repository root)
python main.py
```

## Project Structure

```
forge-portfolio/
├── main.py              # Entry point and main window
├── config.json          # Optional settings (only refresh_interval is read)
├── portfolio.json       # Holdings data (required)
├── requirements.txt     # Python dependencies
├── data/                # Prices, history, FX, indicators, Fear & Greed
├── ui/                  # Holdings table, chart, and Fear & Greed gauge
├── reports/             # PDF report placeholder (not wired up)
└── utils/               # Currency helper and logging placeholder
```

## Tech Stack

- **UI**: PyQt5
- **Market Data**: yfinance, requests
- **Analysis**: pandas, pandas-ta, mplfinance, matplotlib
- **Reports**: reportlab (listed; report generation is not wired up)
- **Notifications**: plyer (listed; notifications are not wired up)

## License

This project is for personal use.
