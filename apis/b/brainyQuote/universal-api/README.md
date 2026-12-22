# <img src="https://images.mindcloud.co/apps/icons/brainy-quote_1776349372738.png" alt="BrainyQuote logo" width="28" height="28"> BrainyQuote: Universal API

Daily quote feeds from BrainyQuote, including today's, art, funny, love, and nature quote feeds.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/brainyQuote/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.brainyquote.com
- **Vendor API docs:** https://www.brainyquote.com/feeds/todays_quote

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Art Quote of the Day](actions/get-art-quote-of-the-day.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brainyQuote/actions/get-art-quote-of-the-day/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (5)

### Quote

| Action | Operation | Description |
| --- | --- | --- |
| [Get Art Quote of the Day](actions/get-art-quote-of-the-day.md) | read | Retrieves the BrainyQuote art quote of the day feed. |
| [Get Funny Quote of the Day](actions/get-funny-quote-of-the-day.md) | read | Retrieves the BrainyQuote funny quote of the day feed. |
| [Get Love Quote of the Day](actions/get-love-quote-of-the-day.md) | read | Retrieves the BrainyQuote love quote of the day feed. |
| [Get Nature Quote of the Day](actions/get-nature-quote-of-the-day.md) | read | Retrieves the BrainyQuote nature quote of the day feed. |
| [Get Today's Quotes](actions/get-todays-quotes.md) | read | Retrieves the BrainyQuote quote of the day feed. |

