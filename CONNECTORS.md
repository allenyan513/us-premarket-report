# Connectors

This plugin uses one connected service.

## Connected Services

| Service | Purpose                                        | Status    |
|---------|------------------------------------------------|-----------|
| Gmail   | Send HTML report email directly to the user    | Connected |

## How Gmail is used

The `generate-report` skill builds a fully styled HTML email and sends it directly
to wsyanligang@gmail.com using the Gmail connector.

The email body IS the complete report — no PDF attachment is used.

> Note: If the Gmail connector only supports draft creation (`gmail_create_draft`),
> the skill will save the report as a draft and notify you to open Gmail and click Send.
> Direct sending (`gmail_send_email`) is used automatically if available.

## Portfolio Data

Portfolio data is read from a **local CSV file** on your computer. You will be asked
to provide the file path each time you run the report (e.g., `/Users/allen/portfolio.csv`).

No cloud storage connection is required.
