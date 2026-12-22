# <img src="https://images.mindcloud.co/apps/icons/images-2_1774298007987.png" alt="Abstract IP Intelligence logo" width="28" height="28"> Abstract IP Intelligence: Universal API

Analyze an IP address for geolocation, company, ASN, timezone, currency, domain, and security signals using Abstract IP Intelligence.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/abstractIPIntelligence/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.abstractapi.com
- **Vendor API docs:** https://docs.abstractapi.com/api/ip-intelligence

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Intelligence](actions/get-ip-intelligence.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abstractIPIntelligence/actions/get-ip-intelligence/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Ip Intelligence

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Intelligence](actions/get-ip-intelligence.md) | read | Retrieves IP intelligence from Abstract IP Intelligence. |

