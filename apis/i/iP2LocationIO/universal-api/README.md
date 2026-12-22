# <img src="https://images.mindcloud.co/apps/icons/i-p2location-io_1774273049765.png" alt="IP2Location IO logo" width="28" height="28"> IP2Location IO: Universal API

Look up IP geolocation and network details

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iP2LocationIO/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ip2location.io/
- **Vendor API docs:** https://www.ip2location.io/ip2location-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Geolocation](actions/get-ip-geolocation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2LocationIO/actions/get-ip-geolocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "8.8.8.8"
  }
}'
```

## Actions (1)

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Geolocation](actions/get-ip-geolocation.md) | read |  |

