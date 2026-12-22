# <img src="https://images.mindcloud.co/apps/icons/cd03dbb0-314d-4fac-bcd8-194045109a82-2_1774283950263.png" alt="Microsoft Clarity logo" width="28" height="28"> Microsoft Clarity: Universal API

Export recent Microsoft Clarity dashboard insights for traffic, engagement, devices, browsers, URLs, and campaigns.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/microsoftClarity/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://clarity.microsoft.com/
- **Vendor API docs:** https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-data-export-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Project Live Insights](actions/get-project-live-insights.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftClarity/actions/get-project-live-insights/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Project Live Insight

| Action | Operation | Description |
| --- | --- | --- |
| [Get Project Live Insights](actions/get-project-live-insights.md) | read | Retrieves project live insights from Microsoft Clarity. |

