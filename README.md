# Promodescuentos Scraper & Scoring Workflow for n8n

This repository contains a reusable **n8n workflow** that scrapes the latest deals from [Promodescuentos](https://www.promodescuentos.com/), runs a quick machine‑learning check against each entry using a local LLM (via [Ollama](https://github.com/jmorganca/ollama) or similar), and publishes qualifying offers to a Telegram channel.  
The goal is to help you surface only the deals that are likely to be good, based on votes and a simple AI‑powered classifier.

## Files

| File | Purpose |
|------|---------|
| `n8n_promodescuentos_workflow.json` | Exported workflow that you can import directly into your n8n instance. |
| `README.md` | This file. Instructions on how to configure and use the workflow. |

## How it works

1. A **Cron** node triggers every 15 minutes (configurable) and requests the page defined by `PROMO_BASE_URL`.  
2. The **HTTP Request** node fetches the HTML of the deals page.  
3. A **Function** node (`Parse HTML`) uses [`cheerio`](https://www.npmjs.com/package/cheerio) to parse the HTML and extract the title, price, link and vote count for each deal.  
4. Another **Function** node (`LLM Analysis`) calls your local LLM endpoint (via Ollama or equivalent) to classify whether the deal is “OK” or should be rejected. You can customise the prompt and model.  
5. An **If** node (`Filter Deals`) allows only items whose analysis contains `OK` to continue.  
6. Qualifying deals are sent to a Telegram chat via the **HTTP Request** node (`Send To Telegram`).

## Configuration

The workflow uses a few environment variables to keep credentials and URLs out of the workflow itself.  
Make sure to define these variables in your n8n instance (via Settings → Variables) or replace the expressions with static values before importing.

| Variable | Description |
|---------|-------------|
| `PROMO_BASE_URL` | Base URL for the list of deals to scrape. Defaults to `https://www.promodescuentos.com/` if not set. |
| `OLLAMA_HOST` | URL of your local LLM API (e.g. `http://localhost:11434/api/generate`). |
| `LLM_MODEL` | Name of the model to use with your LLM (default is `mistral:7b-instruct`). |
| `TELEGRAM_TOKEN` | Telegram bot token. Obtain from BotFather on Telegram. |
| `TELEGRAM_CHAT_ID` | Chat ID where messages should be sent. It can be a channel or group chat. |

Optionally, you can edit the workflow in n8n to change the scraping frequency, adjust the CSS selectors, or add additional steps (e.g. Notion logging).

### Installing cheerio

The `Parse HTML` function node relies on the `cheerio` library to parse the HTML. If your n8n environment does not have `cheerio` available globally, you can install it by running:

```bash
npm install cheerio
```

inside the n8n installation directory or by building a custom Docker image. Another option is to replace the parsing logic with the built‑in **HTML Extract** node.

## Usage

1. Clone this repository or download the `n8n_promodescuentos_workflow.json` file.
2. Log into your n8n instance and navigate to **Workflows** → **Import**.
3. Select `n8n_promodescuentos_workflow.json` and confirm the import.
4. Define the environment variables listed above in your n8n settings.
5. Activate the workflow.  
   Every 15 minutes it will scrape Promodescuentos, run a simple AI check, and post the best deals to your Telegram chat.

## Disclaimer

This workflow is provided as an example. Web page structures can change, and scraping can be subject to terms of service. Please respect the target website’s **robots.txt** and usage policies. Adjust the rate limits and parsing rules to avoid excessive load.
