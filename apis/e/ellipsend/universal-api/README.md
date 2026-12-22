# <img src="https://images.mindcloud.co/apps/icons/ellipsend_1774871497001.png" alt="Ellipsend logo" width="28" height="28"> Ellipsend: Universal API

Manage social contacts, labels, statuses, products, and DM workflows

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ellipsend/latest
- **Category:** Sales & CRM / CRM
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://ellipsend.com
- **Vendor API docs:** https://api.ellipsend.com/v1/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Statuses](actions/list-statuses.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ellipsend/actions/list-statuses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Activity

| Action | Operation | Description |
| --- | --- | --- |
| [Create Activity](actions/create-activity.md) | create | Creates a new activity in Ellipsend. |
| [Get Activity](actions/get-activity.md) | read | Retrieves an activity from Ellipsend by ID. |

### Activity Type

| Action | Operation | Description |
| --- | --- | --- |
| [Get Activity Type](actions/get-activity-type.md) | read | Retrieves an activity type from Ellipsend by ID. |
| [List Activity Types](actions/list-activity-types.md) | read | Retrieves activity types from Ellipsend. |

### Assignee

| Action | Operation | Description |
| --- | --- | --- |
| [Get Assignee](actions/get-assignee.md) | read | Retrieves an assignee from Ellipsend by ID. |
| [List Assignees](actions/list-assignees.md) | read | Retrieves assignees from Ellipsend. |

### Company

| Action | Operation | Description |
| --- | --- | --- |
| [Get Company](actions/get-company.md) | read | Retrieves your company details from Ellipsend. |

### Contact

| Action | Operation | Description |
| --- | --- | --- |
| [Update Contact](actions/update-contact.md) | update | Updates a contact in Ellipsend by token. |

### Label

| Action | Operation | Description |
| --- | --- | --- |
| [Create Label](actions/create-label.md) | create | Creates a new label in Ellipsend. |
| [Delete Label](actions/delete-label.md) | delete | Deletes an existing label from Ellipsend. |
| [Get Label](actions/get-label.md) | read | Retrieves a label from Ellipsend by ID. |
| [List Labels](actions/list-labels.md) | read | Retrieves labels from Ellipsend. |
| [Update Label](actions/update-label.md) | update | Updates an existing label in Ellipsend. |

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [Create Product](actions/create-product.md) | create | Creates a new product in Ellipsend. |
| [Get Product](actions/get-product.md) | read | Retrieves a product from Ellipsend by ID. |
| [List Products](actions/list-products.md) | read | Retrieves products from Ellipsend. |

### Status

| Action | Operation | Description |
| --- | --- | --- |
| [Create Status](actions/create-status.md) | create | Creates a new status in Ellipsend. |
| [Delete Status](actions/delete-status.md) | delete | Deletes an existing status from Ellipsend. |
| [Get Status](actions/get-status.md) | read | Retrieves a status from Ellipsend by ID. |
| [List Statuses](actions/list-statuses.md) | read | Retrieves statuses from Ellipsend. |
| [Update Status](actions/update-status.md) | update | Updates an existing status in Ellipsend. |

