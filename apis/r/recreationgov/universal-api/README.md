# <img src="https://images.mindcloud.co/apps/icons/recreationgov_1776271257020.png" alt="Recreation.gov logo" width="28" height="28"> Recreation.gov: Universal API

Official API wrapper for Recreation.gov RIDB and developer-portal APIs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recreationgov/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ridb.recreation.gov/docs
- **Vendor API docs:** https://ridb.recreation.gov/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Public Organizations](actions/list-public-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recreationgov/actions/list-public-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (24)

### Facility

| Action | Operation | Description |
| --- | --- | --- |
| [Create Facility](actions/create-facility.md) | create | Creates a new facility in Recreation.gov. |
| [Get Facility](actions/get-facility.md) | read | Retrieves a facility from Recreation.gov. |
| [Update Facility](actions/update-facility.md) | update | Updates an existing facility in Recreation.gov. |

### Facility Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Facility Activity](actions/create-facility-activity.md) | create | Creates a facility activity in Recreation.gov. |
| [List Facility Activities](actions/list-facility-activities.md) | read | Retrieves activities for a facility from Recreation.gov. |
| [Update Facility Activity](actions/update-facility-activity.md) | update | Updates a facility activity in Recreation.gov. |

### Facility Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Facility Address](actions/create-facility-address.md) | create | Creates a facility address in Recreation.gov. |
| [List Facility Addresses](actions/list-facility-addresses.md) | read | Retrieves addresses for a facility from Recreation.gov. |
| [Update Facility Address](actions/update-facility-address.md) | update | Updates a facility address in Recreation.gov. |

### Public Activity

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Activities](actions/list-public-activities.md) | read |  |

### Public Asset

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Assets](actions/list-public-assets.md) | read |  |

### Public Organization

| Action | Operation | Description |
| --- | --- | --- |
| [List Public Organizations](actions/list-public-organizations.md) | read |  |

### Rec Area

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rec Area](actions/create-rec-area.md) | create | Creates a new recreation area in Recreation.gov. |
| [Get Rec Area](actions/get-rec-area.md) | read | Retrieves a recreation area from Recreation.gov. |
| [Update Rec Area](actions/update-rec-area.md) | update | Updates an existing recreation area in Recreation.gov. |

### Rec Area Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rec Area Activity](actions/create-rec-area-activity.md) | create | Creates a recreation area activity in Recreation.gov. |
| [List Rec Area Activities](actions/list-rec-area-activities.md) | read | Retrieves activities for a recreation area from Recreation.gov. |
| [Update Rec Area Activity](actions/update-rec-area-activity.md) | update | Updates a recreation area activity in Recreation.gov. |

### Rec Area Address

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rec Area Address](actions/create-rec-area-address.md) | create | Creates a recreation area address in Recreation.gov. |
| [List Rec Area Addresses](actions/list-rec-area-addresses.md) | read | Retrieves addresses for a recreation area from Recreation.gov. |
| [Update Rec Area Address](actions/update-rec-area-address.md) | update | Updates a recreation area address in Recreation.gov. |

### Rec Area Event

| Action | Operation | Description |
| --- | --- | --- |
| [Create Rec Area Event](actions/create-rec-area-event.md) | create | Creates a recreation area event in Recreation.gov. |
| [List Rec Area Events](actions/list-rec-area-events.md) | read | Retrieves events for a recreation area from Recreation.gov. |
| [Update Rec Area Event](actions/update-rec-area-event.md) | update | Updates a recreation area event in Recreation.gov. |

