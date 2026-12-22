# <img src="https://images.mindcloud.co/apps/icons/next-dns_1776278396861.png" alt="NextDNS logo" width="28" height="28"> NextDNS: Universal API

Manage NextDNS profiles, configuration lists, analytics, and logs through the official NextDNS API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/nextDNS/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://nextdns.io
- **Vendor API docs:** https://nextdns.io/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Profile](actions/get-profile.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  }
}'
```

## Actions (30)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Add Allowlist Domain](actions/add-allowlist-domain.md) | create | Creates an allowlist domain entry in a NextDNS profile. |
| [Add Denylist Domain](actions/add-denylist-domain.md) | create | Creates a denylist domain entry in a NextDNS profile. |
| [Clear Logs](actions/clear-logs.md) | delete | Deletes DNS logs from a NextDNS profile. |
| [Create Profile](actions/create-profile.md) | create | Creates a new configuration profile in NextDNS. |
| [Delete Profile](actions/delete-profile.md) | delete | Deletes an existing configuration profile from NextDNS. |
| [Get Analytics Destinations by Country](actions/get-analytics-destinations-by-country.md) | read | Retrieves destination query counts by country from NextDNS analytics. |
| [Get Analytics Devices](actions/get-analytics-devices.md) | read | Retrieves device query counts from NextDNS analytics. |
| [Get Analytics DNSSEC](actions/get-analytics-dnssec.md) | read | Retrieves DNSSEC validation counts from NextDNS analytics. |
| [Get Analytics Domains](actions/get-analytics-domains.md) | read | Retrieves domain query counts from NextDNS analytics. |
| [Get Analytics Encryption](actions/get-analytics-encryption.md) | read | Retrieves encryption query counts from NextDNS analytics. |
| [Get Analytics IP Versions](actions/get-analytics-ip-versions.md) | read | Retrieves IP version counts from NextDNS analytics. |
| [Get Analytics IPs](actions/get-analytics-ips.md) | read | Retrieves IP query counts from NextDNS analytics. |
| [Get Analytics Protocols](actions/get-analytics-protocols.md) | read | Retrieves protocol query counts from NextDNS analytics. |
| [Get Analytics Query Types](actions/get-analytics-query-types.md) | read | Retrieves query type counts from NextDNS analytics. |
| [Get Analytics Reasons](actions/get-analytics-reasons.md) | read | Retrieves query reasons from NextDNS analytics. |
| [Get Analytics Status](actions/get-analytics-status.md) | read | Retrieves query counts by status from NextDNS analytics. |
| [Get Logs](actions/get-logs.md) | read | Retrieves DNS logs from a NextDNS profile. |
| [Get Parental Control](actions/get-parental-control.md) | read | Retrieves parental control settings for a NextDNS profile. |
| [Get Performance Settings](actions/get-performance-settings.md) | read | Retrieves performance settings for a NextDNS profile. |
| [Get Privacy Settings](actions/get-privacy-settings.md) | read | Retrieves privacy settings for a NextDNS profile. |
| [Get Profile](actions/get-profile.md) | read | Retrieves a configuration profile from NextDNS. |
| [Get Security Settings](actions/get-security-settings.md) | read | Retrieves security settings for a NextDNS profile. |
| [List Allowlist](actions/list-allowlist.md) | read | Retrieves allowlist domains for a NextDNS profile. |
| [List Denylist](actions/list-denylist.md) | read | Retrieves denylist domains for a NextDNS profile. |
| [List Profiles](actions/list-profiles.md) | read | Retrieves available configuration profiles from NextDNS. |
| [Update Parental Control](actions/update-parental-control.md) | update | Updates parental control settings for an existing NextDNS profile. |
| [Update Performance Settings](actions/update-performance-settings.md) | update | Updates performance settings for an existing NextDNS profile. |
| [Update Privacy Settings](actions/update-privacy-settings.md) | update | Updates privacy settings for an existing NextDNS profile. |
| [Update Profile](actions/update-profile.md) | update | Updates an existing configuration profile in NextDNS. |
| [Update Security Settings](actions/update-security-settings.md) | update | Updates security settings for an existing NextDNS profile. |

