# US Public Company Filings & Financial Alerts Feed — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://www.sec.gov/cgi-bin/browse-edgar?action=getcurrent&type=8-K&output=atom` in seconds — with **zero headless browser overhead** (`xml-feed` engine) and **Pay-Per-Event** pricing (`$0.005` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/sec-edgar-recent-filings
- **Apify Actor ID:** `furkan_orbeyi/sec-edgar-recent-filings`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-sec-edgar-recent-filings": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/sec-edgar-recent-filings"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "8-K - Brand Engagement Network Inc. (0001838163) (Filer)",
  "link": "https://www.sec.gov/Archives/edgar/data/1838163/000149315226056491/0001493152-26-056491-index.htm",
  "updated": "2026-12-11T17:30:52-05:00",
  "summary": "<b>Filed:</b> 2026-12-11 <b>AccNo:</b> 0001493152-26-056491 <b>Size:</b> 268 KB <br>Item 3.01: Notice of Delisting or Failure to Satisfy a Continued Listing Rule or Standard; Transfer of Listing <br>Item 8.01: Other Events",
  "_sourceUrl": "https://www.sec.gov/cgi-bin/browse-edgar?action=getcurrent&type=8-K&output=atom",
  "_extractedAt": "2026-12-13T21:23:35.377Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~sec-edgar-recent-filings/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
