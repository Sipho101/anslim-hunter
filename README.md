# 🎯 CAN SLIM Hunter

A powerful stock screening tool combining **William O'Neil's CAN SLIM methodology** with **Mark Minervini's trading strategy** for identifying high-momentum growth stocks.

## Features

- 📊 **CAN SLIM Stock Screening** - Automated screening against all 7 CAN SLIM criteria
- 📈 **Technical Analysis** - Minervini's trend analysis & breakout detection
- 💼 **Portfolio Tracking** - Monitor your tracked stocks in real-time
- 🔙 **Backtesting** - Test strategies against historical data
- 📱 **Interactive Dashboard** - Streamlit-powered visualization
- 🔔 **Alert System** - Real-time notifications for setups
- 🎯 **TradingView Integration** - Sync with your TradingView charts

## What is CAN SLIM?

**William O'Neil's CAN SLIM** criteria:
- **C**urrent Quarterly Earnings & Sales
- **A**nnual Earnings Growth
- **N**ew Products/Services/Management
- **S**upply & Demand (institutional ownership)
- **L**eader or Laggard (relative price strength)
- **I**nstitutional Sponsorship
- **M**arket Direction (overall trend)

## What is Minervini's Methodology?

**Mark Minervini's Trend Template** includes:
- Price above 50-day, 150-day, and 200-day moving averages
- 50-day MA above 150-day MA above 200-day MA
- 52-week high close to recent price
- 52-week low is 1.5x+ higher than 52-week low
- Positive breakouts from consolidation patterns

## Quick Start

### Installation

```bash
pip install -r requirements.txt
```

### Run the Dashboard

```bash
streamlit run dashboard.py
```

### Screen Stocks

```python
from canslim_screener import CANSLIMScreener

screener = CANSLIMScreener()
results = screener.screen_stocks(['AAPL', 'MSFT', 'NVDA', 'TSLA'])
print(results)
```

## Project Structure

```
canslim-hunter/
├── data_fetcher.py              # Fetch stock data from yfinance
├── canslim_screener.py          # O'Neil's CAN SLIM criteria
├── technical_analysis.py        # Minervini's trend rules
├── backtester.py                # Backtest trading strategies
├── alert_system.py              # Notification system
├── dashboard.py                 # Streamlit UI
├── trading_view_sync.py         # TradingView integration
├── requirements.txt             # Dependencies
├── config.py                    # Configuration settings
└── README.md
```

## Configuration

Edit `config.py` to set:
- Stock universe/watchlist
- Alert thresholds
- TradingView API credentials
- Claude API key (for AI analysis)

## TradingView Integration

1. Create a webhook in TradingView alerts
2. Point it to your deployment
3. Receive alerts when setups form

## Claude AI Integration

Leverage Claude API for:
- Stock analysis summaries
- Setup quality assessment
- Risk analysis
- Trading recommendations

## Backtesting

Test your strategies:

```python
from backtester import Backtester

bt = Backtester()
results = bt.backtest('canslim_minervini', start_date='2023-01-01')
print(results.stats())
```

## Contributing

Contributions welcome! Areas to help:
- Additional screening criteria
- Machine learning enhancements
- Advanced backtesting scenarios
- Mobile app development

## Disclaimer

**This is for educational purposes only.** Not financial advice. Always do your own research and consult with a financial advisor before trading.

## License

MIT License - See LICENSE file

## Resources

- [William O'Neil - "The Successful Investor"](https://www.investor.gov)
- [Mark Minervini - "Trade Like a Stock Market Wizard"](https://markminervini.com)
- [TradingView Documentation](https://www.tradingview.com/pine-script-docs/)
- [Anthropic Claude API](https://console.anthropic.com)

---

**Happy hunting! 🚀📈**
