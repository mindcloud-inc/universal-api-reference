# <img src="https://images.mindcloud.co/apps/icons/epion_1776432274462.png" alt="Epion logo" width="28" height="28"> Epion: Universal API

Access current Epion Air indoor air-quality measurements, including CO2, temperature, humidity, and pressure readings for devices connected to an Epion account.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/epion/latest
- **Category:** IT Operations / Observability
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://epion.nl
- **Vendor API docs:** https://epion.nl/integraties

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Current Measurements](actions/list-current-measurements.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epion/actions/list-current-measurements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Devices

| Action | Operation | Description |
| --- | --- | --- |
| [List Current Measurements](actions/list-current-measurements.md) | read | Retrieves current device measurements from Epion. |

