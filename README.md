<div align="center">

# ⚡ Pine Script → Tradetron Native Converter (MCP)

**Turn any TradingView Pine Script strategy into a native, validated Tradetron option-buying strategy — zero webhooks, zero syntax guesswork.**

[![Version](https://img.shields.io/badge/Version-v2.0-2563EB?style=for-the-badge)](https://github.com/passiontrader/pinescript-to-tradetron-mcp/blob/main/prompt.md)
[![Tradetron MCP](https://img.shields.io/badge/Powered_By-Tradetron_MCP-7C3AED?style=for-the-badge)](https://github.com/passiontrader/pinescript-to-tradetron-mcp/blob/main/prompt.md)
[![Pine Script](https://img.shields.io/badge/TradingView-Pine_Script-131722?style=for-the-badge&logo=tradingview&logoColor=white)](https://github.com/passiontrader/pinescript-to-tradetron-mcp/blob/main/prompt.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=for-the-badge)](LICENSE)

<br />

**[📄 Open `prompt.md` (Copy & Paste Ready)](https://github.com/passiontrader/pinescript-to-tradetron-mcp/blob/main/prompt.md)** · **[⚡ Quick Start](#-quick-start)** · **[🛡️ Safety Guardrails](#%EF%B8%8F-built-in-safety--execution-guardrails)** · **[🎛️ Overrides](#%EF%B8%8F-custom-overrides)**

</div>

---

## 🎯 What Is This?

Most traders connect TradingView to Tradetron using **webhooks**, which require paid TradingView alert plans, suffer from alert misfires, and cannot be backtested natively inside Tradetron.

This repository provides a battle-tested **v2 System Prompt** ([`prompt.md`](https://github.com/passiontrader/pinescript-to-tradetron-mcp/blob/main/prompt.md)) designed for AI assistants connected to the **Tradetron MCP (Model Context Protocol)**. Paste your Pine Script strategy and timeframe, and the AI will:

1. **Dissect** your exact Pine Script logic (entries, exits, stops, HTF reads, state variables, and repainting risks).
2. **Verify** every single Tradetron keyword and candle timeframe directly against the live Tradetron MCP — never guessing syntax.
3. **Present** a complete Strategy Brief and line-by-line Pine → Tradetron translation table for your approval.
4. **Build, validate, and dry-run** the strategy as a **draft template** in your Tradetron account (never deploying or running paid backtests without your explicit consent).

---

## 🚀 Quick Start

### Prerequisites
- An AI client connected to your **Tradetron MCP** server (e.g., Claude Desktop, Cursor, or any MCP-compatible client).
- A **TradingView Pine Script `strategy()`** you want to convert.

### 3-Step Usage
1. **Copy the full prompt** from [`prompt.md`](https://github.com/passiontrader/pinescript-to-tradetron-mcp/blob/main/prompt.md).
2. **Fill in the bottom `MY INPUT` block** with your desired timeframe, optional overrides, and Pine Script code:
   ```text
   ==================== MY INPUT ====================
   TIMEFRAME: 5m
   OVERRIDES: BANKNIFTY, 2 lots, square-off 15:15

   PINE STRATEGY CODE:
   //@version=5
   strategy("My Strategy", overlay=true)
   ...
   ```
3. **Review the Strategy Brief** the AI generates, reply **`yes`** to confirm, and get your ready-to-inspect **Tradetron Draft Template URL** + backtestability verdict.

---

## ⚙️ Default Strategy Architecture

Out of the box, every converted strategy follows a clean **Intraday Option Buying** house pattern (all customizable via `OVERRIDES`):

| Parameter | Default Setting |
| :--- | :--- |
| **Underlying** | `NIFTY 50` (dynamically resolves `NFO` / `BFO` symbols when overridden) |
| **Signal Source** | Underlying Index Spot candles (`Volume` / `VWAP` auto-routed to Current-Month Future) |
| **Trade Type** | Option Buying only — Long → **BUY ATM CE** \| Short → **BUY ATM PE** |
| **Expiry & Product** | `Current Week` · `MIS` (Intraday) |
| **Quantity** | `1 lot` (pulled dynamically from Tradetron — never hardcoded) |
| **Position Limit** | `1` net open position at a time (Set 1 & Set 2 mutually exclusive, no pyramiding) |
| **Entry Window** | MCP-verified first valid candle close → `15:00 IST` |
| **Universal Exit** | `15:10 IST` daily (5-minute buffer before broker RMS auto-square-off) |
| **Draft Safety** | Always asks for confirmation before creating; **never** auto-deploys |

---

## 🎛️ Custom Overrides

You don't need to edit the prompt to tweak settings. Just drop any combination into the `OVERRIDES:` line:

| Override Example | Effect |
| :--- | :--- |
| `BANKNIFTY` / `SENSEX` / `FINNIFTY` | Switches underlying spot, futures (for volume), exchange (`NFO`/`BFO`), and option legs |
| `2 lots` | Changes position sizing per entry |
| `ATM+1` / `ITM1` | Adjusts option strike selection |
| `square-off 15:15` | Changes Universal Exit time |
| `expiry_day=next_week` | Avoids expiry-day theta crush & gamma spikes |
| `expiry_cutoff=14:00` | Stops fresh entries early on expiry day |
| `max_trades=3` | Caps total trades per day |
| `daily_max_loss=3000` | Adds a daily loss circuit breaker |
| `no confirm` | Skips the confirmation pause if nothing in the Pine code is ambiguous |

---

## 🛡️ Built-In Safety & Execution Guardrails (v2)

Naive AI conversions often crash at runtime or loop endlessly in live markets. [`prompt.md`](https://github.com/passiontrader/pinescript-to-tradetron-mcp/blob/main/prompt.md) enforces strict engineering guardrails:

- **Zero Syntax Hallucinations:** Mandatory `tt_lookup_keyword` / `tt_find_keyword` checks + `tt_validate_markdown` loop until zero errors and zero warnings remain.
- **Table vs. Series Protection:** Strictly separates table-input indicators (`RSI`, `ATR`, `ADX`, `Supertrend`, `Stochastic`) from series-input indicators (`EMA`, `SMA`, `MACD`, `Bollinger`) to prevent runtime crashes.
- **Same-Candle Re-Entry Lock:** Automatically locks re-entry when a state-based entry (e.g., `Close > EMA`) is paired with an intrabar `LTP` stop-loss, preventing instant whipsaw loops.
- **Mutual Exclusion Guard:** Ensures Set 1 (CE) and Set 2 (PE) cannot accidentally open simultaneously unless your Pine script explicitly holds both sides.
- **Pending Breakout Support:** Properly translates Pine `strategy.entry(..., stop=..., limit=...)` breakout orders into `LTP` triggers instead of waiting for candle close.
- **Repainting & Indicator Audits:** Flags `lookahead_on`, unconfirmed HTF reads, and `calc_on_every_tick=true` upfront—and pauses if you accidentally paste an `indicator()` instead of a `strategy()`.
- **Honest Webhook Fallback:** If a strategy genuinely cannot be replicated faithfully in native Tradetron, the AI tells you plainly and gives you the TradingView webhook mapping instead of building a broken approximation.

---

## 🔄 Conversion Pipeline

```text
  Paste Pine Script + Timeframe
               │
               ▼
  [1] MCP Quickstart & Candle Grid Verification
               │
               ▼
  [2] Full Code Audit (Indicators, State Vars, Repainting Check)
               │
               ▼
  [3] Strategy Brief + Pine → Tradetron Translation Table  ──► [Your Approval]
               │
               ▼
  [4] Keyword Lookup → Markdown Build → Validate Until Clean
               │
               ▼
  [5] Dry Run → Create Draft Template → Check Backtestability
```

---

## ⚠️ Expected Differences vs. TradingView

Before running live or comparing backtests, keep these platform differences in mind:

- **Spot vs. Option Premium:** Pine Script backtests linear index spot P&L; Tradetron executes ATM options where delta, theta, IV, and bid-ask spread affect final P&L.
- **Intrabar Stop Execution:** Tradetron's historical backtester evaluates stops on candle open/close rather than intrabar highs/lows.
- **Candle Grid Alignment:** TradingView aligns intraday NSE candles to `09:15`, whereas Tradetron uses a midnight-aligned grid—meaning the first candle of the day can differ on timeframes like `10m`, `30m`, `45m`, `75m`, and `1h+`.

---

## 📜 License & Disclaimer

Distributed under the **MIT License**. Curated by **[@passiontrader](https://github.com/passiontrader)**.

> **Disclaimer:** This repository is for educational and automation-workflow purposes only and does not constitute financial or investment advice. Always review generated draft templates thoroughly and paper-trade before deploying real capital.

---

<div align="center">

**Found this useful?** Drop a ⭐ on the repo and share it with fellow algo traders!

</div>
