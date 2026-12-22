# <img src="https://images.mindcloud.co/apps/icons/images-35_1774977499250.png" alt="IronWiFi logo" width="28" height="28"> IronWiFi: Universal API

Manage IronWiFi users, vouchers, captive portals, access infrastructure, and reporting through the IronWiFi REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ironWiFi/latest
- **Category:** IT Operations / Security & Identity
- **Actions:** 26
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ironwifi.com/
- **Vendor API docs:** https://api.ironwifi.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Users](actions/list-users.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ironWiFi/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (26)

### Access_point

| Action | Operation | Description |
| --- | --- | --- |
| [List Access Points](actions/list-access-points.md) | read | Retrieves access points from IronWiFi. |

### Accounting_report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Accounting Report](actions/get-accounting-report.md) | read | Retrieves RADIUS accounting logs from IronWiFi. |

### Attribute

| Action | Operation | Description |
| --- | --- | --- |
| [List Attributes](actions/list-attributes.md) | read | Retrieves attributes for a specific table from IronWiFi. |

### Authentication_report

| Action | Operation | Description |
| --- | --- | --- |
| [Get Authentication Report](actions/get-authentication-report.md) | read | Retrieves RADIUS authentication logs from IronWiFi. |

### Captive_portal

| Action | Operation | Description |
| --- | --- | --- |
| [List Captive Portals](actions/list-captive-portals.md) | read | Retrieves captive portals from IronWiFi. |

### Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [List Configurations](actions/list-configurations.md) | read | Retrieves configurations from IronWiFi. |

### Connector

| Action | Operation | Description |
| --- | --- | --- |
| [List Connectors](actions/list-connectors.md) | read | Retrieves connectors from IronWiFi. |

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [List Devices](actions/list-devices.md) | read | Retrieves devices from IronWiFi. |

### Employee

| Action | Operation | Description |
| --- | --- | --- |
| [List Employees](actions/list-employees.md) | read | Retrieves employees from IronWiFi. |

### Fleet

| Action | Operation | Description |
| --- | --- | --- |
| [List Fleets](actions/list-fleets.md) | read | Retrieves fleets from IronWiFi. |

### Group

| Action | Operation | Description |
| --- | --- | --- |
| [List Groups](actions/list-groups.md) | read | Retrieves groups from IronWiFi. |

### Guest

| Action | Operation | Description |
| --- | --- | --- |
| [List Guests](actions/list-guests.md) | read | Retrieves guests from IronWiFi. |

### Guest_profile

| Action | Operation | Description |
| --- | --- | --- |
| [List Guest Profiles](actions/list-guest-profiles.md) | read | Retrieves guest profiles from IronWiFi. |

### Network

| Action | Operation | Description |
| --- | --- | --- |
| [List Networks](actions/list-networks.md) | read | Retrieves networks from IronWiFi. |

### Organization_unit

| Action | Operation | Description |
| --- | --- | --- |
| [List Organization Units](actions/list-organization-units.md) | read | Retrieves organization units from IronWiFi. |

### Organization_unit_group_mapping

| Action | Operation | Description |
| --- | --- | --- |
| [List Org Unit Group Mappings](actions/list-org-unit-group-mappings.md) | read | Retrieves organization unit group mappings from IronWiFi. |

### Shared_file

| Action | Operation | Description |
| --- | --- | --- |
| [List Shared Files](actions/list-shared-files.md) | read | Retrieves shared files from IronWiFi. |

### Tariff

| Action | Operation | Description |
| --- | --- | --- |
| [List Tariffs](actions/list-tariffs.md) | read | Retrieves tariffs from IronWiFi. |

### Tariff_group

| Action | Operation | Description |
| --- | --- | --- |
| [List Tariff Groups](actions/list-tariff-groups.md) | read | Retrieves tariff groups from IronWiFi. |

### Theme

| Action | Operation | Description |
| --- | --- | --- |
| [List Themes](actions/list-themes.md) | read | Retrieves themes from IronWiFi. |

### Translation

| Action | Operation | Description |
| --- | --- | --- |
| [List Translations](actions/list-translations.md) | read | Retrieves translations from IronWiFi. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from IronWiFi. |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [List Variables](actions/list-variables.md) | read | Retrieves variables from IronWiFi. |

### Vehicle

| Action | Operation | Description |
| --- | --- | --- |
| [List Vehicles](actions/list-vehicles.md) | read | Retrieves vehicles from IronWiFi. |

### Venue

| Action | Operation | Description |
| --- | --- | --- |
| [List Venues](actions/list-venues.md) | read | Retrieves venues from IronWiFi. |

### Voucher

| Action | Operation | Description |
| --- | --- | --- |
| [List Vouchers](actions/list-vouchers.md) | read | Retrieves vouchers from IronWiFi. |

