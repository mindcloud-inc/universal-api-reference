# <img src="https://images.mindcloud.co/apps/icons/i-p2whois_1774455688975.png" alt="IP2WHOIS logo" width="28" height="28"> IP2WHOIS: Universal API

Lookup domain WHOIS records and hosted domains by IP

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iP2WHOIS/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ip2whois.com/
- **Vendor API docs:** https://www.ip2location.io/documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Lookup Domain WHOIS](actions/lookup-domain-whois.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2WHOIS/actions/lookup-domain-whois/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "example.com"
  }
}'
```

## Actions (2)

### Hosted Domain Result

| Action | Operation | Description |
| --- | --- | --- |
| [List Hosted Domains by IP](actions/list-hosted-domains-by-ip.md) | read | Finds hosted domains in IP2WHOIS by IP address. |

### Whois Record

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Domain WHOIS](actions/lookup-domain-whois.md) | read | Retrieves domain WHOIS details from IP2WHOIS. |

