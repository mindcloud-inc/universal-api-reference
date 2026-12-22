# <img src="https://images.mindcloud.co/apps/icons/minerstat_1776279366030.png" alt="Minerstat logo" width="28" height="28"> Minerstat: Universal API

Track mining coin, hardware, and pool data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/minerstat/latest
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://minerstat.com
- **Vendor API docs:** https://api.minerstat.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Coins](actions/list-coins.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/minerstat/actions/list-coins/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Coin

| Action | Operation | Description |
| --- | --- | --- |
| [List Coins](actions/list-coins.md) | read | Retrieves coins from the Minerstat catalog. |

### Hardware

| Action | Operation | Description |
| --- | --- | --- |
| [List Hardware](actions/list-hardware.md) | read | Retrieves mining hardware from the Minerstat catalog. |

### Pool

| Action | Operation | Description |
| --- | --- | --- |
| [List Pools](actions/list-pools.md) | read | Retrieves mining pools from the Minerstat catalog. |

