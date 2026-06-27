# HSI 5-Minute Automatic Trading Signal Website

A beautiful, interactive **Streamlit web application** built directly from the complete trading logic developed in our session.

## What it does

- **Automatic Engine Simulator**: Exactly mimics the production system that reacts **whenever a new closed 5-minute bar arrives during Hong Kong trading hours** (09:30–16:00 HKT, Mon–Fri).
- Uses the full **4-criteria confluence**:
  1. VWAP Pullback or Breakout + Volume
  2. EMA9 crosses above EMA20 + Volume surge
  3. RSI exiting oversold + confirmation
  4. Positive Volume Inflow
- Includes the original daily MA Crossover backtester.
- Clean visuals, market status, signal tables, and charts.

## Run the Website Locally

```bash
cd hsi_trading_website

# Install dependencies
pip install -r requirements.txt

# Run the app
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`.

## Key Pages / Tabs

1. **Automatic Live Simulator** — Click the button to "receive" a new 5m bar and see if the automatic system would fire a trade (only during HK hours).
2. **Signal Scanner** — Full multi-stock scan with detailed criteria breakdown + price chart with signals.
3. **MA Crossover Backtest** — Daily 50/200 system for reference.

## Connection to Production Code

The exact same functions (`generate_signals`, `calculate_indicators`, `is_hk_trading_hours`, etc.) power both:
- This website (demo + monitoring)
- `futu_live_feed.py` + `live_futu_signal_system.py` (real execution via Futu)

For live automatic trading with orders:
- Use the Python scripts with a running FutuOpenD instance.
- The web app is perfect for monitoring and testing parameter ideas.

## Customization

- Edit `selected_tickers` or add more from the full HSI list.
- Tweak `qty_per_signal` and risk settings in the sidebar.
- Extend with your own criteria or risk rules.

Enjoy the automatic system!
