# US Pre-Market Report Plugin

Automated daily briefing for US stock investors. Before the market opens, this plugin
reads your local portfolio CSV, fetches pre-market prices and index futures, searches
for macro events and individual stock news, and delivers a beautifully styled HTML
email report straight to your inbox.

## What It Does

Every weekday before the US market opens, the plugin:

1. Reads your portfolio from a local CSV file — tickers, average cost, position size
2. Fetches pre-market prices for each holding via web search
3. Pulls S&P 500, Nasdaq 100, and Dow Jones futures data
4. Searches for macro events (Fed news, CPI, jobs data, earnings calendar)
5. Finds the latest news headlines for each stock in your portfolio
6. Composes a rich HTML email report with color-coded data and a styled layout
7. Sends it directly to your inbox before the opening bell

## Skills

### `generate-report`
Runs the full report workflow on demand. Say any of:
- "Generate pre-market report"
- "Run morning report"
- "开盘报告" / "盘前报告"
- "Check my portfolio before open"

You will be asked for your local CSV file path when the skill starts.

## Required Connectors

| Service | Purpose                      |
|---------|------------------------------|
| Gmail   | Send the HTML report by email |

Connect Gmail in **Cowork Settings → Connectors**.

No Google Drive or Google Sheets connection is needed.

## Portfolio Format

Your CSV file should have these columns:

| Column      | Description                        | Example |
|-------------|------------------------------------|---------|
| `ticker`    | Stock ticker symbol                | AAPL    |
| `avg_price` | Your average purchase price (USD)  | 170.00  |
| `position`  | Number of shares held              | 100     |
| `percent`   | Portfolio weight (%)               | 25.5    |

Column names are flexible — the plugin will match common variations
(e.g., `symbol`, `cost_basis`, `shares`, `weight`).

## Scheduling

To run this report automatically on a schedule, use Cowork's built-in scheduled task
feature. Create a scheduled task with a prompt like:

```
Generate a US pre-market report.
Portfolio CSV path: /Users/allen/portfolio.csv
```

## Example Email Output

The report email features:
- Dark gradient header with date and generation time
- Color-coded market sentiment banner (Bullish / Neutral / Cautious)
- Three index futures cards (S&P 500, Nasdaq 100, Dow Jones)
- Full portfolio table with pre-market prices, change %, estimated value, and P&L
- Today's macro events with HIGH / MEDIUM / LOW impact badges
- Key market headlines
- Per-stock news section with 1–2 headlines per holding

## Data Sources

All market data is retrieved via web search at report generation time. The plugin
queries financial sources including Yahoo Finance, MarketWatch, Reuters, and CNBC.
Data is indicative pre-market pricing and may differ from official opening prices.

**This report is for informational purposes only. It is not financial advice.**
