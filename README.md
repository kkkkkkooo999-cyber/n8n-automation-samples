# n8n automation samples

Three n8n workflows I built for small teams that run on Google Sheets and Gmail, plus a docker-compose file for running n8n yourself with Postgres and Redis.

## Workflows

| File | What it does |
|---|---|
| [`workflows/form-orders-dedupe.json`](workflows/form-orders-dedupe.json) | Takes orders from a web form through a webhook. Each order gets a readable order ID (like `ORD-261201-4K9QZ2`). If the same order arrives twice, because someone double-clicked or the webhook retried, it isn't added again, and the form gets the original order ID back. The team gets one email per new order. |
| [`workflows/lead-follow-up-reminders.json`](workflows/lead-follow-up-reminders.json) | Runs every morning at 09:15. It reads a Leads sheet and emails the lead owner (or the team) about inquiries whose follow-up date has come. It writes the reminder date back to the sheet so nobody gets reminded twice. Reminders go to your own team, never to the lead. |
| [`workflows/overdue-invoice-reminders.json`](workflows/overdue-invoice-reminders.json) | Runs every day at 09:00. It reads an Invoices sheet and sends the team one digest of everything that's overdue and not marked paid. A client only gets a reminder if that row says YES in `Send_Client_Reminder`. After that it stamps the reminder date. |

All three use only built-in nodes. You'll need Google Sheets and Gmail credentials in n8n. Every setting you'd change (spreadsheet ID, team email, prefixes) is in the **Config** node, and the sticky notes inside each workflow explain the setup.

`sample-sheets/` has the header row for each sheet, so you can set up the columns the workflows expect.

## Import

1. In n8n, open **Workflows**, then **Import from File**, and pick one of the JSON files.
2. Connect your Google Sheets and Gmail credentials on the nodes that ask for them.
3. In **Config**, replace `YOUR_SPREADSHEET_ID` and `YOUR_TEAM_EMAIL@example.com`.
4. Run it once by hand before you turn it on.

Or from the command line on a self-hosted instance:

    n8n import:workflow --input=workflows/form-orders-dedupe.json

I imported all three into a fresh n8n (latest image, December 2026) and they loaded without errors. I haven't run them end to end against a real Google account yet, so check the column names against your sheet on the first run.

## Getting web data into your sheets

If the data you want isn't in a sheet yet, I use [Browse AI](https://partners.browse.ai/3hgwroe1n4tx) to pull it from websites and send it to Google Sheets, so the workflows above have something to read.

*Affiliate link: I may earn a commission if you sign up, at no extra cost to you.*

## Self-hosted n8n

[`self-hosted/docker-compose.yml`](self-hosted/docker-compose.yml) starts n8n in queue mode with Postgres 16, Redis 7 and one worker. n8n only listens on `127.0.0.1:5678`, so your existing reverse proxy handles HTTPS and nothing new is exposed to the internet.

    cd self-hosted
    cp .env.example .env    # set the passwords and your hostname
    docker compose up -d

I tested this on a Debian box: all four containers came up, and `/healthz` returned 200.

## License

MIT.
