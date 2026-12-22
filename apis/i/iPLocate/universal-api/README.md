# <img src="https://images.mindcloud.co/apps/icons/i-plocate_1775828216830.png" alt="IPLocate logo" width="28" height="28"> IPLocate: Universal API

IPLocate provides IP geolocation and intelligence lookups, including country, city, ASN, privacy, company, hosting, abuse, and historical IP data.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/iPLocate/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 32
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.iplocate.io
- **Vendor API docs:** https://www.iplocate.io/docs/ip-intelligence-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Lookup Current IP](actions/lookup-current-ip.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPLocate/actions/lookup-current-ip/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (32)

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Company](actions/lookup-company.md) | read |  |
| [Lookup Company Name](actions/lookup-company-name.md) | read |  |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Abuse Contact](actions/lookup-abuse-contact.md) | read |  |
| [Lookup Abuse Email](actions/lookup-abuse-email.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Batch Lookup](actions/batch-lookup.md) | read |  |
| [Lookup Anonymous Status](actions/lookup-anonymous-status.md) | read |  |
| [Lookup ASN](actions/lookup-asn.md) | read |  |
| [Lookup ASN Number](actions/lookup-asn-number.md) | read |  |
| [Lookup ASN Route](actions/lookup-asn-route.md) | read |  |
| [Lookup Bogon Status](actions/lookup-bogon-status.md) | read |  |
| [Lookup Calling Code](actions/lookup-calling-code.md) | read |  |
| [Lookup City](actions/lookup-city.md) | read |  |
| [Lookup Continent](actions/lookup-continent.md) | read |  |
| [Lookup Coordinates](actions/lookup-coordinates.md) | read |  |
| [Lookup Country](actions/lookup-country.md) | read |  |
| [Lookup Country Code](actions/lookup-country-code.md) | read |  |
| [Lookup Currency Code](actions/lookup-currency-code.md) | read |  |
| [Lookup Current IP](actions/lookup-current-ip.md) | read |  |
| [Lookup Current IP Custom Fields](actions/lookup-current-ip-custom-fields.md) | read |  |
| [Lookup Custom Fields](actions/lookup-custom-fields.md) | read |  |
| [Lookup Historical IP](actions/lookup-historical-ip.md) | read |  |
| [Lookup Hosting](actions/lookup-hosting.md) | read |  |
| [Lookup Hosting Provider](actions/lookup-hosting-provider.md) | read |  |
| [Lookup Hosting Status](actions/lookup-hosting-status.md) | read |  |
| [Lookup IP](actions/lookup-ip.md) | read |  |
| [Lookup Postal Code](actions/lookup-postal-code.md) | read |  |
| [Lookup Privacy](actions/lookup-privacy.md) | read |  |
| [Lookup Proxy Status](actions/lookup-proxy-status.md) | read |  |
| [Lookup Subdivision](actions/lookup-subdivision.md) | read |  |
| [Lookup Time Zone](actions/lookup-time-zone.md) | read |  |
| [Lookup Tor Status](actions/lookup-tor-status.md) | read |  |
| [Lookup VPN Status](actions/lookup-vpn-status.md) | read |  |

