# <img src="https://images.mindcloud.co/apps/icons/spondyr-square-icon_1775157487478.png" alt="Spondyr logo" width="28" height="28"> Spondyr: Universal API

Spondyr is a correspondence platform for generating, delivering, tracking, and administering templates and related configuration through its REST API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/spondyr/latest
- **Category:** Communication / Email Communications
- **Actions:** 15
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.spondyr.io/
- **Vendor API docs:** https://client.spondyr.io/Public/Public/APIDocumentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Transaction Types](actions/list-transaction-types.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/spondyr/actions/list-transaction-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (15)

### Custom Objects

| Action | Operation | Description |
| --- | --- | --- |
| [Create Condition](actions/create-condition.md) | create | Creates a new condition for a transaction type in Spondyr. |
| [Create Transaction Type](actions/create-transaction-type.md) | create | Creates a new transaction type in Spondyr. |
| [Delete Condition](actions/delete-condition.md) | delete | Deletes an existing condition for a transaction type from Spondyr. |
| [Delete Transaction Type](actions/delete-transaction-type.md) | delete | Deletes an existing transaction type from Spondyr. |
| [Get Condition](actions/get-condition.md) | read | Retrieves a condition for a transaction type in Spondyr. |
| [Get Transaction Type](actions/get-transaction-type.md) | read | Retrieves a transaction type from Spondyr. |
| [List Conditions](actions/list-conditions.md) | read | Retrieves conditions for a transaction type in Spondyr. |
| [List Transaction Types](actions/list-transaction-types.md) | read | Retrieves transaction types from Spondyr. |
| [Update Condition](actions/update-condition.md) | update | Updates an existing condition for a transaction type in Spondyr. |
| [Update Transaction Type](actions/update-transaction-type.md) | update | Updates an existing transaction type in Spondyr. |

### Events

| Action | Operation | Description |
| --- | --- | --- |
| [Create Event Type](actions/create-event-type.md) | create | Creates a new event type for a transaction type in Spondyr. |
| [Delete Event Type](actions/delete-event-type.md) | delete | Deletes an existing event type for a transaction type from Spondyr. |
| [Get Event Type](actions/get-event-type.md) | read | Retrieves an event type for a transaction type in Spondyr. |
| [List Event Types](actions/list-event-types.md) | read | Retrieves event types for a transaction type in Spondyr. |
| [Update Event Type](actions/update-event-type.md) | update | Updates an existing event type for a transaction type in Spondyr. |

