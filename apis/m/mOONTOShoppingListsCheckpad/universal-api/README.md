# <img src="https://images.mindcloud.co/apps/icons/moonto-checkpad-icon_1776434042778.png" alt="MOONTO Shopping Lists - Checkpad logo" width="28" height="28"> MOONTO Shopping Lists - Checkpad: Universal API

Access MOONTO shopping lists, checkpads, list items, and related events through the official MOONTO API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mOONTOShoppingListsCheckpad/latest
- **Category:** Commerce
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.moonto.app/products/checkpad
- **Vendor API docs:** https://api.moonto.app/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Lists](actions/list-lists.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (10)

### Checkpad

| Action | Operation | Description |
| --- | --- | --- |
| [Get Checkpad Details](actions/get-checkpad-details.md) | read | Retrieves current checkpad details from Checkpad. |
| [List Checkpads](actions/list-checkpads.md) | read | Retrieves a list of checkpads from Checkpad. |

### Checkpad Event

| Action | Operation | Description |
| --- | --- | --- |
| [List Checkpad Events](actions/list-checkpad-events.md) | read | Retrieves checkpad event records from Checkpad. |

### List

| Action | Operation | Description |
| --- | --- | --- |
| [Get List Details](actions/get-list-details.md) | read | Retrieves shopping list details from Checkpad. |
| [List Lists](actions/list-lists.md) | read | Retrieves a list of shopping lists from Checkpad. |

### List Event

| Action | Operation | Description |
| --- | --- | --- |
| [List List Events](actions/list-list-events.md) | read | Retrieves shopping list events from Checkpad. |

### List Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add List Item](actions/add-list-item.md) | create | Creates a new shopping list item in Checkpad. |
| [Check List Item](actions/check-list-item.md) | update | Marks a shopping list item as done in Checkpad. |
| [Delete List Item](actions/delete-list-item.md) | delete | Deletes a shopping list item from Checkpad. |
| [List List Items](actions/list-list-items.md) | read | Retrieves shopping list items from Checkpad. |

