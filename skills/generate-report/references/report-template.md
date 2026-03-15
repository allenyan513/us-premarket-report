# HTML Email Report Template

Use the HTML below as the base for every report. Replace all `{{PLACEHOLDER}}` tokens
with real data. Preserve all inline styles — email clients strip external CSS.

---

## Placeholder Reference

| Placeholder | Example Value |
|---|---|
| `{{WEEKDAY_DATE}}` | Monday, March 16, 2026 |
| `{{GENERATED_TIME}}` | 08:31 ET |
| `{{SENTIMENT_LABEL}}` | BULLISH / NEUTRAL / CAUTIOUS |
| `{{SENTIMENT_SUMMARY}}` | Futures pointing to a positive open |
| `{{SENTIMENT_BG}}` | #15803d (bullish) / #b45309 (neutral) / #b91c1c (cautious) |
| `{{SP500_PRICE}}` | 5,621 |
| `{{SP500_CHANGE}}` | ↑ +0.42% |
| `{{SP500_COLOR}}` | #16a34a (positive) or #dc2626 (negative) |
| `{{NQ_PRICE}}` | 19,884 |
| `{{NQ_CHANGE}}` | ↑ +0.61% |
| `{{NQ_COLOR}}` | #16a34a or #dc2626 |
| `{{DJ_PRICE}}` | 41,230 |
| `{{DJ_CHANGE}}` | ↑ +0.28% |
| `{{DJ_COLOR}}` | #16a34a or #dc2626 |
| `{{PORTFOLIO_ROWS}}` | HTML `<tr>` rows (see Row Template below) |
| `{{TOTAL_VALUE}}` | $59,800 |
| `{{TOTAL_PNL}}` | +$1,230 |
| `{{TOTAL_PNL_PCT}}` | +2.10% |
| `{{TOTAL_PNL_COLOR}}` | #16a34a or #dc2626 |
| `{{MACRO_ROWS}}` | HTML rows for macro events (see Macro Row Template) |
| `{{HEADLINES}}` | HTML `<li>` items for key headlines |
| `{{STOCK_NEWS}}` | HTML blocks per ticker (see Stock News Template) |
| `{{REPORT_DATE}}` | March 16, 2026 |

---

## Portfolio Row Template

Repeat this `<tr>` block for each holding:

```html
<tr style="border-bottom:1px solid #f1f5f9;">
  <td style="padding:10px 12px;font-weight:700;color:#1e293b;font-size:14px;">{{TICKER}}</td>
  <td style="padding:10px 12px;color:#64748b;font-size:13px;">${{AVG_COST}}</td>
  <td style="padding:10px 12px;color:#64748b;font-size:13px;">{{SHARES}}</td>
  <td style="padding:10px 12px;font-weight:600;color:#1e293b;font-size:14px;">${{PREMKT_PRICE}}</td>
  <td style="padding:10px 12px;font-weight:700;font-size:14px;color:{{CHANGE_COLOR}};">{{CHANGE_PCT}}</td>
  <td style="padding:10px 12px;color:#1e293b;font-size:13px;">${{EST_VALUE}}</td>
  <td style="padding:10px 12px;font-weight:600;font-size:13px;color:{{PNL_COLOR}};">{{UNREALIZED_PNL}}</td>
</tr>
```

## Macro Event Row Template

```html
<tr style="border-bottom:1px solid #f1f5f9;">
  <td style="padding:8px 12px;font-size:13px;color:#64748b;white-space:nowrap;">{{EVENT_TIME}} ET</td>
  <td style="padding:8px 12px;font-size:13px;color:#1e293b;font-weight:600;">{{EVENT_NAME}}</td>
  <td style="padding:8px 12px;">
    <span style="font-size:11px;font-weight:700;padding:2px 8px;border-radius:4px;
      background:{{IMPACT_BG}};color:{{IMPACT_FG}};">{{IMPACT}}</span>
  </td>
</tr>
```
Impact colors: HIGH → bg `#fef2f2`, fg `#b91c1c` | MEDIUM → bg `#fffbeb`, fg `#b45309` | LOW → bg `#f0fdf4`, fg `#15803d`

## Stock News Block Template

```html
<div style="margin-bottom:16px;padding-bottom:16px;border-bottom:1px solid #f1f5f9;">
  <table width="100%" cellpadding="0" cellspacing="0" border="0">
    <tr>
      <td>
        <span style="font-size:14px;font-weight:800;color:#1e293b;">{{TICKER}}</span>
        &nbsp;
        <span style="font-size:12px;color:#94a3b8;">{{COMPANY_NAME}}</span>
      </td>
      <td style="text-align:right;">
        <span style="font-size:13px;font-weight:700;color:{{CHANGE_COLOR}};">{{CHANGE_PCT}}</span>
      </td>
    </tr>
  </table>
  <ul style="margin:6px 0 0;padding-left:18px;color:#475569;font-size:13px;line-height:1.6;">
    <li>{{HEADLINE_1}}</li>
    <li>{{HEADLINE_2}}</li>
  </ul>
</div>
```

---

## Full HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>US Pre-Market Report -- {{WEEKDAY_DATE}}</title>
</head>
<body style="margin:0;padding:0;background-color:#eef2f7;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',Roboto,Arial,sans-serif;">

<table width="100%" cellpadding="0" cellspacing="0" border="0" style="background:#eef2f7;padding:28px 16px;">
<tr><td align="center">

  <table width="660" cellpadding="0" cellspacing="0" border="0"
    style="max-width:660px;width:100%;background:#ffffff;border-radius:14px;
           overflow:hidden;box-shadow:0 4px 32px rgba(15,23,42,0.10);">

    <!-- HEADER -->
    <tr>
      <td style="background:linear-gradient(135deg,#0f172a 0%,#1e3a5f 55%,#0f4c81 100%);
                 padding:32px 36px 28px;">
        <div style="font-size:11px;letter-spacing:2.5px;text-transform:uppercase;
                    color:#60a5fa;font-weight:700;margin-bottom:10px;">DAILY BRIEFING</div>
        <div style="font-size:26px;font-weight:800;color:#ffffff;
                    letter-spacing:-0.3px;margin-bottom:6px;">&#128202; US Pre-Market Report</div>
        <div style="font-size:14px;color:#93c5fd;">
          {{WEEKDAY_DATE}} &nbsp;&middot;&nbsp; Generated {{GENERATED_TIME}}
        </div>
      </td>
    </tr>

    <!-- SENTIMENT BANNER -->
    <tr>
      <td style="background:{{SENTIMENT_BG}};padding:11px 36px;text-align:center;">
        <span style="font-size:13px;font-weight:700;color:#ffffff;letter-spacing:0.5px;">
          MARKET SENTIMENT: {{SENTIMENT_LABEL}} &nbsp;&middot;&nbsp; {{SENTIMENT_SUMMARY}}
        </span>
      </td>
    </tr>

    <!-- INDEX FUTURES -->
    <tr>
      <td style="padding:28px 36px 24px;">
        <div style="font-size:11px;font-weight:700;letter-spacing:2px;
                    text-transform:uppercase;color:#94a3b8;margin-bottom:16px;">
          INDEX FUTURES
        </div>
        <table width="100%" cellpadding="0" cellspacing="0" border="0">
          <tr>
            <td width="32%" style="text-align:center;padding:18px 10px;
                background:#f8fafc;border-radius:10px;">
              <div style="font-size:11px;color:#64748b;font-weight:600;
                          text-transform:uppercase;letter-spacing:0.5px;margin-bottom:8px;">S&amp;P 500</div>
              <div style="font-size:22px;font-weight:800;color:#0f172a;margin-bottom:4px;">{{SP500_PRICE}}</div>
              <div style="font-size:14px;font-weight:700;color:{{SP500_COLOR}};">{{SP500_CHANGE}}</div>
            </td>
            <td width="4%"></td>
            <td width="32%" style="text-align:center;padding:18px 10px;
                background:#f8fafc;border-radius:10px;">
              <div style="font-size:11px;color:#64748b;font-weight:600;
                          text-transform:uppercase;letter-spacing:0.5px;margin-bottom:8px;">Nasdaq 100</div>
              <div style="font-size:22px;font-weight:800;color:#0f172a;margin-bottom:4px;">{{NQ_PRICE}}</div>
              <div style="font-size:14px;font-weight:700;color:{{NQ_COLOR}};">{{NQ_CHANGE}}</div>
            </td>
            <td width="4%"></td>
            <td width="32%" style="text-align:center;padding:18px 10px;
                background:#f8fafc;border-radius:10px;">
              <div style="font-size:11px;color:#64748b;font-weight:600;
                          text-transform:uppercase;letter-spacing:0.5px;margin-bottom:8px;">Dow Jones</div>
              <div style="font-size:22px;font-weight:800;color:#0f172a;margin-bottom:4px;">{{DJ_PRICE}}</div>
              <div style="font-size:14px;font-weight:700;color:{{DJ_COLOR}};">{{DJ_CHANGE}}</div>
            </td>
          </tr>
        </table>
      </td>
    </tr>

    <!-- DIVIDER -->
    <tr><td style="padding:0 36px;"><div style="height:1px;background:#e2e8f0;"></div></td></tr>

    <!-- PORTFOLIO TABLE -->
    <tr>
      <td style="padding:24px 36px;">
        <div style="font-size:11px;font-weight:700;letter-spacing:2px;
                    text-transform:uppercase;color:#94a3b8;margin-bottom:16px;">
          MY PORTFOLIO &mdash; PRE-MARKET SNAPSHOT
        </div>
        <table width="100%" cellpadding="0" cellspacing="0" border="0"
          style="border-collapse:collapse;">
          <tr style="background:#f8fafc;">
            <th style="padding:10px 12px;text-align:left;font-size:11px;font-weight:700;
                       color:#64748b;text-transform:uppercase;letter-spacing:0.5px;
                       border-bottom:2px solid #e2e8f0;">Ticker</th>
            <th style="padding:10px 12px;text-align:left;font-size:11px;font-weight:700;
                       color:#64748b;text-transform:uppercase;letter-spacing:0.5px;
                       border-bottom:2px solid #e2e8f0;">Avg Cost</th>
            <th style="padding:10px 12px;text-align:left;font-size:11px;font-weight:700;
                       color:#64748b;text-transform:uppercase;letter-spacing:0.5px;
                       border-bottom:2px solid #e2e8f0;">Shares</th>
            <th style="padding:10px 12px;text-align:left;font-size:11px;font-weight:700;
                       color:#64748b;text-transform:uppercase;letter-spacing:0.5px;
                       border-bottom:2px solid #e2e8f0;">Pre-Mkt</th>
            <th style="padding:10px 12px;text-align:left;font-size:11px;font-weight:700;
                       color:#64748b;text-transform:uppercase;letter-spacing:0.5px;
                       border-bottom:2px solid #e2e8f0;">Change</th>
            <th style="padding:10px 12px;text-align:left;font-size:11px;font-weight:700;
                       color:#64748b;text-transform:uppercase;letter-spacing:0.5px;
                       border-bottom:2px solid #e2e8f0;">Est. Value</th>
            <th style="padding:10px 12px;text-align:left;font-size:11px;font-weight:700;
                       color:#64748b;text-transform:uppercase;letter-spacing:0.5px;
                       border-bottom:2px solid #e2e8f0;">Unrealized P&amp;L</th>
          </tr>
          {{PORTFOLIO_ROWS}}
          <tr style="background:#f8fafc;">
            <td colspan="5" style="padding:12px;font-size:13px;font-weight:700;
                color:#1e293b;text-align:right;border-top:2px solid #e2e8f0;">TOTAL</td>
            <td style="padding:12px;font-size:14px;font-weight:800;color:#1e293b;
                border-top:2px solid #e2e8f0;">{{TOTAL_VALUE}}</td>
            <td style="padding:12px;font-size:14px;font-weight:800;
                color:{{TOTAL_PNL_COLOR}};border-top:2px solid #e2e8f0;">
              {{TOTAL_PNL}} ({{TOTAL_PNL_PCT}})
            </td>
          </tr>
        </table>
        <div style="margin-top:8px;font-size:11px;color:#94a3b8;font-style:italic;">
          Pre-market prices are indicative and may differ from the official open price.
        </div>
      </td>
    </tr>

    <!-- DIVIDER -->
    <tr><td style="padding:0 36px;"><div style="height:1px;background:#e2e8f0;"></div></td></tr>

    <!-- MACRO EVENTS -->
    <tr>
      <td style="padding:24px 36px;">
        <div style="font-size:11px;font-weight:700;letter-spacing:2px;
                    text-transform:uppercase;color:#94a3b8;margin-bottom:16px;">
          TODAY'S MACRO EVENTS
        </div>
        <table width="100%" cellpadding="0" cellspacing="0" border="0"
          style="border-collapse:collapse;">
          {{MACRO_ROWS}}
        </table>
        <div style="margin-top:20px;">
          <div style="font-size:12px;font-weight:700;text-transform:uppercase;
                      letter-spacing:1px;color:#94a3b8;margin-bottom:10px;">KEY HEADLINES</div>
          <ul style="margin:0;padding-left:18px;color:#475569;font-size:13px;line-height:1.8;">
            {{HEADLINES}}
          </ul>
        </div>
      </td>
    </tr>

    <!-- DIVIDER -->
    <tr><td style="padding:0 36px;"><div style="height:1px;background:#e2e8f0;"></div></td></tr>

    <!-- STOCK NEWS -->
    <tr>
      <td style="padding:24px 36px;">
        <div style="font-size:11px;font-weight:700;letter-spacing:2px;
                    text-transform:uppercase;color:#94a3b8;margin-bottom:20px;">
          STOCK NEWS
        </div>
        {{STOCK_NEWS}}
      </td>
    </tr>

    <!-- FOOTER -->
    <tr>
      <td style="background:#f8fafc;padding:18px 36px;border-top:1px solid #e2e8f0;
                 text-align:center;">
        <div style="font-size:11px;color:#94a3b8;line-height:1.6;">
          US Pre-Market Report &nbsp;&middot;&nbsp; {{REPORT_DATE}} &nbsp;&middot;&nbsp; Data via web search<br>
          Prices are pre-market indicative only. <strong>Not financial advice.</strong>
        </div>
      </td>
    </tr>

  </table>

</td></tr>
</table>

</body>
</html>
```

---

## Tone and Style Guidelines

- Keep language factual and neutral — this is an information report, not a recommendation
- Use precise numbers (not "roughly" or "about")
- If data is unavailable, render `<span style="color:#94a3b8">N/A</span>` rather than leaving blank
- For market sentiment: Bullish (futures avg > +0.5%), Neutral (-0.5% to +0.5%), Cautious (< -0.5%)
