# <img src="https://images.mindcloud.co/apps/icons/ipregistry_1773959219621.png" alt="Ipregistry logo" width="28" height="28"> Ipregistry: Universal API

IP geolocation, threat intelligence, autonomous system, and user-agent parsing API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ipregistry/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ipregistry.co
- **Vendor API docs:** https://ipregistry.co/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Origin IP Lookup](actions/get-origin-ip-lookup.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ipregistry/actions/get-origin-ip-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Autonomous System

| Action | Operation | Description |
| --- | --- | --- |
| [Get ASN Lookup](actions/get-asn-lookup.md) | read |  |
| [Get Batch ASN Lookup](actions/get-batch-asn-lookup.md) | read |  |
| [Get Origin ASN Lookup](actions/get-origin-asn-lookup.md) | read |  |

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get Batch IP Lookup](actions/get-batch-ip-lookup.md) | read |  |
| [Get IP Lookup](actions/get-ip-lookup.md) | read |  |
| [Get Origin IP Lookup](actions/get-origin-ip-lookup.md) | read |  |

### User Agent

| Action | Operation | Description |
| --- | --- | --- |
| [Parse Origin User Agent](actions/parse-origin-user-agent.md) | read |  |
| [Parse User Agents](actions/parse-user-agents.md) | read |  |

