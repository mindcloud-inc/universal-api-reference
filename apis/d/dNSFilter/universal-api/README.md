# <img src="https://images.mindcloud.co/apps/icons/d-nsfilter_1774023225394.png" alt="DNSFilter logo" width="28" height="28"> DNSFilter: Universal API

Protect networks, block threats, and manage DNS filtering policies

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dNSFilter/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 40
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.dnsfilter.com/
- **Vendor API docs:** https://api.dnsfilter.com/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Networks](actions/list-networks.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dNSFilter/actions/list-networks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (40)

### Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application](actions/get-application.md) | read |  |
| [List All Applications](actions/list-all-applications.md) | read |  |
| [List Applications](actions/list-applications.md) | read |  |

### Application Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Application Category](actions/get-application-category.md) | read |  |
| [List Application Categories](actions/list-application-categories.md) | read |  |

### Block Page

| Action | Operation | Description |
| --- | --- | --- |
| [Get Block Page](actions/get-block-page.md) | read |  |
| [List Block Pages](actions/list-block-pages.md) | read |  |

### Category

| Action | Operation | Description |
| --- | --- | --- |
| [Get Category](actions/get-category.md) | read |  |
| [List All Categories](actions/list-all-categories.md) | read |  |
| [List Categories](actions/list-categories.md) | read |  |

### Domain Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Bulk Lookup Domains](actions/bulk-lookup-domains.md) | read |  |
| [Lookup Domain](actions/lookup-domain.md) | read |  |

### Domain Note

| Action | Operation | Description |
| --- | --- | --- |
| [Get Domain Note](actions/get-domain-note.md) | read |  |

### Ip Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get IP Address](actions/get-ip-address.md) | read |  |
| [List All IP Addresses](actions/list-all-ip-addresses.md) | read |  |
| [List IP Addresses](actions/list-ip-addresses.md) | read |  |

### Ip Verification

| Action | Operation | Description |
| --- | --- | --- |
| [Verify IP Address](actions/verify-ip-address.md) | read |  |

### Mac Address

| Action | Operation | Description |
| --- | --- | --- |
| [Get MAC Address](actions/get-mac-address.md) | read |  |
| [List All MAC Addresses](actions/list-all-mac-addresses.md) | read |  |
| [List MAC Addresses](actions/list-mac-addresses.md) | read |  |

### Network

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network](actions/get-network.md) | read |  |
| [List All Networks](actions/list-all-networks.md) | read |  |
| [List Networks](actions/list-networks.md) | read |  |

### Network Count

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network Counts](actions/get-network-counts.md) | read |  |

### Network Geo

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network Geo](actions/get-network-geo.md) | read |  |

### Network Lookup

| Action | Operation | Description |
| --- | --- | --- |
| [Lookup Network](actions/lookup-network.md) | read |  |

### Network Subnet

| Action | Operation | Description |
| --- | --- | --- |
| [Get Network Subnet](actions/get-network-subnet.md) | read |  |
| [List Network Subnets](actions/list-network-subnets.md) | read |  |

### Organization

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization](actions/get-organization.md) | read |  |
| [List All Organizations](actions/list-all-organizations.md) | read |  |
| [List Organizations](actions/list-organizations.md) | read |  |

### Organization Setting

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization Settings](actions/get-organization-settings.md) | read |  |

### Organization User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organization User](actions/get-organization-user.md) | read |  |
| [List Organization Users](actions/list-organization-users.md) | read |  |

### Policy

| Action | Operation | Description |
| --- | --- | --- |
| [Get Policy](actions/get-policy.md) | read |  |
| [List All Policies](actions/list-all-policies.md) | read |  |
| [List Policies](actions/list-policies.md) | read |  |

### Policy Application

| Action | Operation | Description |
| --- | --- | --- |
| [Get Policy Application](actions/get-policy-application.md) | read |  |

### Policy Permissive Mode

| Action | Operation | Description |
| --- | --- | --- |
| [Get Policy Permissive Mode](actions/get-policy-permissive-mode.md) | read |  |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read |  |

