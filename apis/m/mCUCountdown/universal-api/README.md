# <img src="https://images.mindcloud.co/apps/icons/mcu-countdown_1785426359979.png" alt="MCU Countdown logo" width="28" height="28"> MCU Countdown: Universal API

Retrieve the next MCU production and its following production from the public MCU Countdown API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mCUCountdown/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Next MCU Production](actions/get-next-mcu-production.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mCUCountdown/actions/get-next-mcu-production/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Mcu Production

| Action | Operation | Description |
| --- | --- | --- |
| [Get Next MCU Production](actions/get-next-mcu-production.md) | read |  |

