# Binance Futures Testnet Trading Bot

## Setup
1. Install dependencies:
pip install -r requirements.txt

2. Add API keys in .env:
API_KEY=your_key
API_SECRET=your_secret

## Run

### Market Order
python cli.py --symbol BTCUSDT --side BUY --type MARKET --quantity 0.002

### Limit Order
python cli.py --symbol BTCUSDT --side SELL --type LIMIT --quantity 0.002 --price 70000

## Features
- Market & Limit orders
- CLI input
- Logging to bot.log
- Error handling