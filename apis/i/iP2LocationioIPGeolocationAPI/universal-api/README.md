# <img src="https://images.mindcloud.co/apps/icons/i-p2locationio-ipgeolocation-api_1776089333373.png" alt="IP2Location.io IP Geolocation logo" width="28" height="28"> IP2Location.io IP Geolocation: Universal API

Look up IP geolocation, domain WHOIS, and hosted domains by IP with IP2Location.io and IP2WHOIS. Bulk IP geolocation is available on supported provider plans.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iP2LocationioIPGeolocationAPI/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ip2location.io
- **Vendor API docs:** https://www.ip2location.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Geolocation](actions/get-ip-geolocation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2LocationioIPGeolocationAPI/actions/get-ip-geolocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "8.8.8.8"
  }
}'
```

## Actions (3)

### Hosted Domain Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Hosted Domains by IP](actions/list-hosted-domains-by-ip.md) | read | Retrieves hosted domains from IP2Location.io by IP address. |

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Geolocation](actions/get-ip-geolocation.md) | read | Retrieves IP geolocation details from IP2Location.io. |

### Whois Record

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Domain WHOIS](actions/lookup-domain-whois.md) | read | Retrieves domain WHOIS details from IP2Location.io by domain name. |

