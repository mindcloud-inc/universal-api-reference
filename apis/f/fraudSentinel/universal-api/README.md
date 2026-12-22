# <img src="https://images.mindcloud.co/apps/icons/fraud-sentinel_1775673951546.png" alt="FraudSentinel logo" width="28" height="28"> FraudSentinel: Universal API

Monitor ad fraud and evaluate traffic IP risk

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fraudSentinel/latest
- **Category:** Marketing / Advertising
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fraudsentinel.com/
- **Vendor API docs:** https://www.clickfreeze.io/restapi

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Risk](actions/get-ip-risk.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fraudSentinel/actions/get-ip-risk/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

## Actions (1)

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Risk](actions/get-ip-risk.md) | read |  |

