> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# Smart Trading (aitrader)

A multi-agent trading analysis tool for Feiniu fnOS: three analysts—technical, news sentiment, and fundamentals—work in parallel to produce reports, bull and bear researchers debate, and the trader outputs direction, confidence, and target position.

**The current version is paper trading only.** It does not connect to real funds and does not send orders to exchanges.

Default port: **8906**. Packaged as `.fpk`.

## Interface Preview

<img src="docs/screenshot.jpg" width="720" alt="Smart Trading interface">

## Features

- **Multi-agent analysis**: Technical / news sentiment / fundamentals run in parallel, followed by a bull–bear debate and the trader's decision
- **Rule-based reasoning fallback**: Runs offline with built-in rules when no model is configured
- **Optional LLM**: Enter any OpenAI-compatible API and let the model participate in judgment
- **Signal Plaza**: Every decision is a signal, with one-click copy trading to the paper account
- **Backtest scoring**: Calculates signal hit rate based on historical prices
- **Autonomous trading**: Automatically executes in the paper account when the confidence threshold is reached, and can be stopped with one click
- **Market support**: Binance / OKX / Bitget / A-shares
- **Risk control and logs**: Position limits, daily trade count limits, and run logs

## Installation

1. Download `aitrader-1.1.0-x86.fpk`
2. Feiniu App Center → Manual installation
3. Open "Smart Trading"; optionally configure the model API and then start an analysis

## Usage

| Module | Description |
| --- | --- |
| Start Analysis | Select an instrument and timeframe to generate analyst reports and a trader decision |
| Signal Plaza | View historical signals and hit rates, and copy trade with one click |
| Market | Display cryptocurrency and A-share market data |
| Trade Records | Paper trading execution details |
| Runtime & Autonomous Trading | Enable/disable autonomous trading and set the confidence threshold |
| Model (Optional) | Configure an OpenAI-compatible API |
| Risk Control | Position and frequency limits |

## Build

```bash
./build/build.sh x86
```

Requirements: Go 1.24+ (standard library only). Output: `dist/aitrader-<version>-x86.fpk`.

## Disclaimer

This project is intended solely for technical learning and research. All trading is paper trading and does not constitute any investment advice. Markets carry risk; make decisions with caution.

## License

MIT License, Copyright (c) 2026 superqiuc.

## Support the Project

If this project helps you, you're welcome to buy the author a coffee. Donations are entirely voluntary and do not affect any functionality.

<img src="docs/donate.jpg" width="300" alt="Alipay QR code">

**Alipay**: Open Alipay → Scan → scan the QR code above.

---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
