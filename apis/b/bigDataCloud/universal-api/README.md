# <img src="https://images.mindcloud.co/apps/icons/big-data-cloud_1775669194024.png" alt="BigDataCloud logo" width="28" height="28"> BigDataCloud: Universal API

Geolocate IPs and enrich location, network, phone, and email data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/bigDataCloud/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.bigdatacloud.com/
- **Vendor API docs:** https://www.bigdatacloud.com/support/getting-started

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get IP Geolocation Report](actions/get-ip-geolocation.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bigDataCloud/actions/get-ip-geolocation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (26)

### Asn

| Action | Operation | Description |
| --- | --- | --- |
| [Get ASN Info Extended](actions/get-asn-info-extended.md) | read | Retrieves extended ASN details from BigDataCloud. |

### Asn Rank List

| Action | Operation | Description |
| --- | --- | --- |
| [List ASN Ranks](actions/list-asn-ranks.md) | read | Retrieves ASN rank data from BigDataCloud. |

### Asn Receiving From

| Action | Operation | Description |
| --- | --- | --- |
| [Get ASN Receiving From](actions/get-asn-receiving-from.md) | read | Retrieves ASN receiving-from information from BigDataCloud. |

### Asn Transit To

| Action | Operation | Description |
| --- | --- | --- |
| [Get ASN Transit To](actions/get-asn-transit-to.md) | read | Retrieves ASN transit-to information from BigDataCloud. |

### Bgp Prefix List

| Action | Operation | Description |
| --- | --- | --- |
| [List BGP Active Prefixes](actions/list-bgp-active-prefixes.md) | read | Retrieves active BGP prefixes from BigDataCloud. |

### Ip Geolocation

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Geolocation with Confidence Area](actions/get-ip-geolocation-with-confidence-area.md) | read | Retrieves IP geolocation with confidence area details from BigDataCloud. |

### Ip Geolocation Report

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Geolocation Report](actions/get-ip-geolocation.md) | read | Retrieves IP geolocation, confidence area, and hazard details from BigDataCloud. |

### Ipv4 Address Space Monitoring

| Action | Operation | Description |
| --- | --- | --- |
| [Get IPv4 Address Space Monitoring](actions/get-ipv4-address-space-monitoring.md) | read | Retrieves IPv4 address space monitoring data from BigDataCloud. |

### Network List

| Action | Operation | Description |
| --- | --- | --- |
| [List Networks by CIDR](actions/list-networks-by-cidr.md) | read | Retrieves network details by CIDR from BigDataCloud. |

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get ASN Info](actions/get-asn-info.md) | read | Retrieves ASN details from BigDataCloud. |
| [Get Country by IP](actions/get-country-by-ip.md) | read | Retrieves country details by IP address from BigDataCloud. |
| [Get Country Info](actions/get-country-info.md) | read | Retrieves country information from BigDataCloud. |
| [Get Hazard Report](actions/get-hazard-report.md) | read | Retrieves hazard report details from BigDataCloud. |
| [Get IP Geolocation](actions/get-ip-geolocation-basic.md) | read | Retrieves IP geolocation details from BigDataCloud. |
| [Get Network by IP](actions/get-network-by-ip.md) | read | Retrieves network details by IP address from BigDataCloud. |
| [Get Time Zone by IP](actions/get-time-zone-by-ip.md) | read | Retrieves time zone details by IP address from BigDataCloud. |
| [Get Time Zone by Location](actions/get-time-zone-by-location.md) | read | Retrieves time zone details by location from BigDataCloud. |
| [Get Time Zone Info](actions/get-time-zone-info.md) | read | Retrieves time zone information from BigDataCloud. |
| [Get User Risk](actions/get-user-risk.md) | read | Retrieves user risk details from BigDataCloud. |
| [Parse User Agent](actions/parse-user-agent.md) | read | Parses a user agent in BigDataCloud. |
| [Reverse Geocode to City](actions/reverse-geocode-to-city.md) | read | Reverse geocodes coordinates to a city in BigDataCloud. |
| [Reverse Geocode with Timezone](actions/reverse-geocode-with-timezone.md) | read | Reverse geocodes coordinates with timezone details in BigDataCloud. |
| [Validate Phone Number](actions/validate-phone-number.md) | read | Validates a phone number in BigDataCloud. |
| [Verify Email Address](actions/verify-email-address.md) | read | Verifies an email address in BigDataCloud. |

### Phone Number Validation

| Action | Operation | Description |
| --- | --- | --- |
| [Validate Phone Number by IP](actions/validate-phone-number-by-ip.md) | read | Validates a phone number by IP address in BigDataCloud. |

### Tor Exit Node List

| Action | Operation | Description |
| --- | --- | --- |
| [List Tor Exit Nodes Geolocated](actions/list-tor-exit-nodes-geolocated.md) | read | Retrieves geolocated Tor exit nodes from BigDataCloud. |

