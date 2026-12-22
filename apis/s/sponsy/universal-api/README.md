# <img src="https://images.mindcloud.co/apps/icons/sponsy_1774625695583.png" alt="Sponsy logo" width="28" height="28"> Sponsy: Universal API

Manage newsletter sponsorships, ad inventory, reporting, and advertiser portals

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/sponsy/latest
- **Category:** Marketing / Advertising
- **Actions:** 23
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://getsponsy.com
- **Vendor API docs:** https://docs.getsponsy.com

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Publications](actions/list-publications.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sponsy/actions/list-publications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (23)

### Customer

| Action | Operation | Description |
| --- | --- | --- |
| [Create Customer](actions/create-customer.md) | create | Creates a customer in Sponsy. |
| [Delete Customer](actions/delete-customer.md) | delete | Deletes a customer from Sponsy. |
| [Get Customer](actions/get-customer.md) | read | Retrieves a customer from Sponsy. |
| [List Customers](actions/list-customers.md) | read | Retrieves customers from Sponsy. |
| [Update Customer](actions/update-customer.md) | update | Updates a customer in Sponsy. |

### Customer Contact

| Action | Operation | Description |
| --- | --- | --- |
| [List Customer Contacts](actions/list-customer-contacts.md) | read | Retrieves customer contacts from Sponsy. |

### Customer Metrics

| Action | Operation | Description |
| --- | --- | --- |
| [Get Customer Metrics](actions/get-customer-metrics.md) | read | Retrieves customer metrics from Sponsy. |

### Placement

| Action | Operation | Description |
| --- | --- | --- |
| [List Publication Placements](actions/list-publication-placements.md) | read | Retrieves publication placements from Sponsy. |

### Publication

| Action | Operation | Description |
| --- | --- | --- |
| [Get Publication](actions/get-publication.md) | read | Retrieves a publication from Sponsy. |
| [List Publications](actions/list-publications.md) | read | Retrieves publications from Sponsy. |

### Publication Placement

| Action | Operation | Description |
| --- | --- | --- |
| [Get Publication Placement](actions/get-publication-placement.md) | read | Retrieves a publication placement from Sponsy. |

### Publication Slot

| Action | Operation | Description |
| --- | --- | --- |
| [Create Publication Slot](actions/create-publication-slot.md) | create | Creates a publication slot in Sponsy. |
| [Get Publication Slot](actions/get-publication-slot.md) | read | Retrieves a publication slot from Sponsy. |
| [List Customer Slots](actions/list-customer-slots.md) | read | Retrieves customer slots from Sponsy. |

### Publication Status

| Action | Operation | Description |
| --- | --- | --- |
| [Get Publication Status](actions/get-publication-status.md) | read | Retrieves a publication status from Sponsy. |

### Slot

| Action | Operation | Description |
| --- | --- | --- |
| [List Publication Slots](actions/list-publication-slots.md) | read | Retrieves publication slots from Sponsy. |

### Slot Update Job

| Action | Operation | Description |
| --- | --- | --- |
| [Update Publication Slot Price](actions/update-publication-slot-price.md) | update | Updates a publication slot price in Sponsy. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Publication Statuses](actions/list-publication-statuses.md) | read | Retrieves publication statuses from Sponsy. |

### Tag

| Action | Operation | Description |
| --- | --- | --- |
| [Create Tag](actions/create-tag.md) | create | Creates a tag in Sponsy. |
| [Delete Tag](actions/delete-tag.md) | delete | Deletes a tag from Sponsy. |
| [Get Tag](actions/get-tag.md) | read | Retrieves a tag from Sponsy. |
| [List Tags](actions/list-tags.md) | read | Retrieves tags from Sponsy. |
| [Update Tag](actions/update-tag.md) | update | Updates a tag in Sponsy. |

