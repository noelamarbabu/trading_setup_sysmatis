# Sys‑Mantis — Project Overview & Quick Start

This README explains the purpose of the project, folder layout, main files, how to run the code for the first time, and troubleshooting tips. It is written for a developer who is opening the project for the first time.

1. Project purpose

- Sys‑Mantis is an AI‑assisted trading utility that: performs historical backtests, runs quick single‑run trade checks, and provides a real‑time monitoring engine with reporting and optional Telegram alerts.
- Main capabilities: backtesting (Excel/PDF outputs), single quick decisions (PDF trade reports), and a stateful real‑time monitor (scheduling + persistent state).

2. Top-level folder structure (what to look for)

- advanced_backtest.js — full historical backtest engine, AI heuristic generation and reporting.
- quick_trade_check.js — single-run decision script that generates a trade PDF and logs results.
- trading_monitor.js — RealTimeTradingSystem class: stateful monitor, scheduling, PDF reports, Telegram alerts.
- trading_sequence.js — simple orchestrator that runs the backtest then the quick check.
- package.json — project scripts and dependencies.
- Documentation/ — supporting docs (this file and Instructions.txt).
- backtest/ — generated backtest outputs (Excel, PDF).
- logs/ — runtime logs and data snapshots (market_data_log.csv, parsed_ai_responses.log, raw_ai_responses.log, trade_history.json).
- Trades/ — generated trade PDF reports.

3. How the code works — high level

- Data fetch: scripts use a market data source (yahoo-finance2) to fetch historical and recent prices.
- Indicator computation: common technical indicators (RSI, SMA, ADX, etc.) are computed to inform decisions.
- AI heuristics: parts of the code call an AI service (Groq SDK in this project) to produce or refine trading heuristics and short JSON advice.
- Decision & reporting: a trading decision (BUY / SELL / HOLD) is produced, logged, and saved into a PDF report. Backtests simulate many trades and produce performance spreadsheets and reports.
- Realtime mode: a state file stores the latest simulated portfolio and decisions so the monitor can persist between runs.

4. Key files and their roles

- advanced_backtest.js — runBacktest: fetches long historical data, computes indicators, solicits AI heuristics, simulates trades, and writes backtest/ outputs.
- quick_trade_check.js — getQuickTradeDecision: small end‑to‑end snapshot + AI advice, create a trade PDF and append to logs/ and Trades/.
- trading_monitor.js — RealTimeTradingSystem: initialize, load/save state, make decisions periodically or on demand, generate detailed PDF reports and send Telegram messages.
- trading_sequence.js — orchestrator used by CI or scheduled runs.

5. First-time setup — step by step (macOS)

1) Open a terminal and change to the project folder, for example:
   cd "/Users/amarbabu/Documents/untitled folder/SyS-MantiS"
2) Install dependencies:
   npm install
   (This installs the packages listed in package.json. The project previously listed dependencies such as yahoo-finance2, technicalindicators, exceljs, dotenv, groq-sdk, node-telegram-bot-api, puppeteer, chartjs-node-canvas.)
3) Create and configure a .env file in the project root. Minimum recommended entries:
   - GROQ_API_KEY_1="your_groq_api_key_here"
   - GROQ_API_KEY_2="your_groq_api_key_here"
   - TELEGRAM_API_TOKEN="your_telegram_bot_token" # optional
   - TELEGRAM_CHAT_ID="your_chat_id" # optional
   - PUPPETEER_EXECUTABLE_PATH="/path/to/chrome" # optional if using system Chrome
     Notes:
   - Never commit .env to version control. Keep secrets private.
   - If you do not have AI keys, parts of the project that call the AI will fail — start with quick_trade_check which can run with mock data if you adapt it.
4) Verify Puppeteer/Chromium:
   - Puppeteer typically downloads Chromium during npm install. If you prefer to use system Chrome, set PUPPETEER_EXECUTABLE_PATH and (optionally) PUPPETEER_SKIP_CHROMIUM_DOWNLOAD.
5) Run a quick example (safe, end‑to‑end small run):
   node quick_trade_check.js
   - This produces a trade PDF in Trades/ and appends a record to logs/trade_history.json.
6) Run a backtest (longer):
   node advanced_backtest.js
   - Backtests produce Excel and PDF outputs in backtest/ and write logs in logs/.
7) Run the realtime monitor once:
   node trading_monitor.js once
   - This runs a single iteration and exits.

6. What to put in .env — simple guidance

- GROQ_API_KEY_1 and GROQ_API_KEY_2: API keys for the AI service the code expects.
- TELEGRAM_API_TOKEN and TELEGRAM_CHAT_ID: if you want the project to send Telegram notifications.
- PUPPETEER_EXECUTABLE_PATH: when running in CI or if Puppeteer should use system Chrome.
- Example .env (do not commit):
  GROQ_API_KEY_1="sk-xxxxxxxx"
  GROQ_API_KEY_2="sk-yyyyyyyy"
  TELEGRAM_API_TOKEN="123456:ABCDEF"
  TELEGRAM_CHAT_ID="987654321"

7. Where outputs go

- backtest/ — Excel spreadsheets and PDF reports from backtests.
- Trades/ — individual trade PDF reports.
- logs/ — CSV/JSON logs and raw AI responses.
- realtime_decisions/ (may be created) — saved state for the realtime monitor.

8. Troubleshooting / common issues

- Missing dependencies: run npm install and check package.json for required packages.
- Puppeteer errors in CI: either let Puppeteer download Chromium or set PUPPETEER_EXECUTABLE_PATH to a system Chrome binary.
- AI errors: ensure GROQ_API_KEY_1 / GROQ_API_KEY_2 are valid and have sufficient quota.
- File permission errors: ensure the Node process has write permissions to logs/, Trades/, and backtest/.

9. Next steps for developers

- To change or tune AI prompts: edit the prompt text in advanced_backtest.js and trading_monitor.js where AI calls are made.
- To integrate a real broker: replace simulated portfolio updates with broker API calls in trading_monitor.js (look for updatePortfolioState or similar functions).
- To change scheduling: modify trading_monitor.js or use OS cron / a process manager.

If you want, I can also commit this README into the repository for you. Let me know and I will add it to Documentation/README.md.
