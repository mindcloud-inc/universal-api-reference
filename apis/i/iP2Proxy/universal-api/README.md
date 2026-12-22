# <img src="https://images.mindcloud.co/apps/icons/i-p2proxy_1775162832034.png" alt="IP2Proxy logo" width="28" height="28"> IP2Proxy: Universal API

Detect proxies and inspect IP intelligence for IP addresses

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iP2Proxy/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ip2location.com
- **Vendor API docs:** https://www.ip2location.com/web-service/ip2proxy

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Proxy Lookup](actions/get-proxy-lookup.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2Proxy/actions/get-proxy-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Credits

| Action | Operation | Description |
| --- | --- | --- |
| [Get Remaining Credits](actions/get-remaining-credits.md) | read | Retrieves remaining web service credits from IP2Proxy. |

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Proxy Lookup](actions/get-proxy-lookup.md) | read | Retrieves proxy details for an IP address from IP2Proxy. |

