---
name: generate-report
description: >
  Use this skill when the user says "generate pre-market report", "run morning report",
  "create opening report", "开盘报告", "盘前报告", "生成报告", or asks to check their
  portfolio before the US market opens. Reads portfolio from a local CSV file, fetches
  pre-market stock prices, index futures, macro events, and stock-specific news, then
  sends a beautifully formatted HTML email directly to the user.
metadata:
  version: "0.2.0"
---

# Generate US Pre-Market Report

Produce a comprehensive pre-market report for the user's US stock portfolio. The report
covers pre-market prices, index futures, macro events, and individual stock news.
Deliver it as a styled HTML email sent directly to wsyanligang@gmail.com.

## Step 1: Load Portfolio from Local CSV

Ask the user to provide the path to their local CSV portfolio file:

> "Please provide the path to your portfolio CSV file (e.g., `/Users/allen/portfolio.csv`)."

Once you have the path, use the Bash tool to read it:

```bash
cat "/path/to/portfolio.csv"
```

Parse the CSV into a list of holdings. Each holding has: ticker symbol, average
cost price, number of shares (position), and portfolio weight (percent).

Expected columns: `ticker`, `avg_price`, `position`, `percent`
Column names are flexible — match common variations: `symbol`, `cost_basis`, `shares`, `weight`.

If the file cannot be read or the portfolio is empty, stop and inform the user.

## Step 2: Fetch Index Futures Data

Use web search to get the current pre-market readings for the three major US index futures:

- Search: `"S&P 500 futures" pre-market today`
- Search: `"Nasdaq 100 futures" pre-market today`
- Search: `"Dow Jones futures" pre-market today`

Extract: current price, change from prior close (points and percent). Note whether
futures are pointing to a gap-up or gap-down open.

## Step 3: Fetch Pre-Market Stock Prices

For each ticker in the portfolio, search for its current pre-market price:

- Search: `[TICKER] stock pre-market price today`

Extract: pre-market price, change from prior close (percent). Calculate estimated
current value of the position (pre-market price × shares). Calculate unrealized P&L
vs. average cost.

Batch tickers efficiently — if there are many holdings, prioritize the largest positions
(by percent weight) first.

## Step 4: Fetch Macro Events & Financial News

Search for today's important economic calendar events and broader market news:

- Search: `US economic calendar today [current date]`
- Search: `stock market news pre-market today [current date]`
- Search: `Federal Reserve news today` (if relevant)
- Search: `US economic data release today` (CPI, jobs, GDP, etc.)

Extract the 3–5 most market-moving events or headlines. Note any scheduled Fed speeches,
major earnings releases, or geopolitical developments.

## Step 5: Fetch Individual Stock News

For each ticker, search for recent news (last 24 hours):

- Search: `[TICKER] stock news today`

Extract 1–2 key headlines per stock. Prioritize: earnings surprises, analyst upgrades/
downgrades, product announcements, or legal/regulatory news. Skip generic market recap
articles. If there are more than 20 tickers, limit news to the top 10 by portfolio weight.

## Step 6: Build the HTML Email

Use the HTML email template from `references/report-template.md` as your base.
Populate every `{{PLACEHOLDER}}` with the real data collected in Steps 2–5.

Color rules for price changes:
- Positive: `color: #16a34a` (green)
- Negative: `color: #dc2626` (red)
- N/A or neutral: `color: #64748b` (gray)

Market Sentiment banner colors:
- Bullish (futures avg > +0.5%): `background: #15803d`
- Neutral (-0.5% to +0.5%): `background: #b45309`
- Cautious (< -0.5%): `background: #b91c1c`

Portfolio table calculations:
- Est. Value = Pre-Mkt Price x Shares
- Unrealized P&L = (Pre-Mkt Price - Avg Cost) x Shares
- Portfolio Total P&L = sum of all Unrealized P&L values

If a data point is unavailable, render it as `<span style="color:#94a3b8">N/A</span>`.

Do NOT attach any PDF. The HTML body IS the complete report.

## Step 7: Send the HTML Email via Gmail

Use the Gmail connector to deliver the report.

Email parameters:
- **To:** `wsyanligang@gmail.com`
- **Subject:** `📊 Pre-Market Report — [Weekday, Month Day, Year]`
- **Body:** The full HTML string built in Step 6

Attempt `gmail_send_email` (direct send) if the tool is available.
If only `gmail_create_draft` is available, use it and clearly tell the user:
> "Your report has been saved to Gmail Drafts — please open Gmail and click Send."

Do NOT include a plain-text fallback body. The HTML IS the full report.

## Error Handling

- Missing pre-market price for a ticker: mark N/A, continue with the rest.
- Email delivery fails entirely: save HTML to the outputs folder and share the
  file path so the user can open it in a browser.
- Always complete the full report even with missing data — partial data is better
  than no report.

## Output Confirmation

After delivery, confirm to the user:
- Report date and time generated
- Number of holdings covered
- Whether email was sent directly or saved as a draft
- One-line market summary (e.g., "Futures pointing to +0.8% open. Portfolio est.
  up ~$X pre-market.")
