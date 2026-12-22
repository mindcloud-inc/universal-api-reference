# <img src="https://images.mindcloud.co/apps/icons/ipdataco_1776184741463.png" alt="ipdata.co logo" width="28" height="28"> ipdata.co: Universal API

Look up IP geolocation, ownership, and threat intelligence

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ipdataco/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 29
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ipdata.co
- **Vendor API docs:** https://docs.ipdata.co

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Details](actions/get-ip-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ipdataco/actions/get-ip-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (29)

### Blocklists

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Blocklists](actions/get-ip-blocklists.md) | read |  |

### Carrier

| Action | Operation | Description |
| --- | --- | --- |
| [Get Caller IP Carrier](actions/get-caller-ip-carrier.md) | read |  |
| [Get IP Carrier](actions/get-ip-carrier.md) | read |  |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Caller IP Company](actions/get-caller-ip-company.md) | read |  |
| [Get IP Company](actions/get-ip-company.md) | read |  |

### Location

| Action | Operation | Description |
| --- | --- | --- |
| [Get Caller IP Basic ASN](actions/get-caller-ip-basic-asn.md) | read |  |
| [Get Caller IP Coordinates](actions/get-caller-ip-coordinates.md) | read |  |
| [Get Caller IP Country](actions/get-caller-ip-country.md) | read |  |
| [Get Caller IP Country Metadata](actions/get-caller-ip-country-metadata.md) | read |  |
| [Get Caller IP Currency](actions/get-caller-ip-currency.md) | read |  |
| [Get Caller IP Details](actions/get-caller-ip-details.md) | read |  |
| [Get Caller IP Languages](actions/get-caller-ip-languages.md) | read |  |
| [Get Caller IP Region And Postal](actions/get-caller-ip-region-and-postal.md) | read |  |
| [Get Caller IP Selected Fields](actions/get-caller-ip-selected-fields.md) | read |  |
| [Get Caller IP Time Zone](actions/get-caller-ip-time-zone.md) | read |  |
| [Get IP Basic ASN](actions/get-ip-basic-asn.md) | read |  |
| [Get IP Coordinates](actions/get-ip-coordinates.md) | read |  |
| [Get IP Country](actions/get-ip-country.md) | read |  |
| [Get IP Country Metadata](actions/get-ip-country-metadata.md) | read |  |
| [Get IP Currency](actions/get-ip-currency.md) | read |  |
| [Get IP Details](actions/get-ip-details.md) | read |  |
| [Get IP Languages](actions/get-ip-languages.md) | read |  |
| [Get IP Region And Postal](actions/get-ip-region-and-postal.md) | read |  |
| [Get IP Selected Fields](actions/get-ip-selected-fields.md) | read |  |
| [Get IP Time Zone](actions/get-ip-time-zone.md) | read |  |

### Reputation Scores

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Reputation Scores](actions/get-ip-reputation-scores.md) | read |  |

### Threat Summary

| Action | Operation | Description |
| --- | --- | --- |
| [Get Caller IP Threat Summary](actions/get-caller-ip-threat-summary.md) | read |  |
| [Get IP Threat Summary](actions/get-ip-threat-summary.md) | read |  |

### Vpn Detection

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP VPN Detection](actions/get-ipvpn-detection.md) | read |  |

