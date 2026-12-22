# <img src="https://images.mindcloud.co/apps/icons/monday-com-default_1782232945550.png" alt="Monday logo" width="28" height="28"> Monday: Universal API

Monday through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/monday/latest
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Boards](actions/get-boards.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monday/actions/get-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Get Board By Id](actions/get-board-by-id.md) | read |  |
| [Get Boards](actions/get-boards.md) | read |  |
| [Get Boards With items](actions/get-boards-with-items.md) | read | Retrieves items and their subitems from a Monday board by column value. |
| [Get Boards With items (GraphQL)](actions/get-boards-with-items-graph-ql.md) | read |  |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Get Columns](actions/get-columns.md) | read |  |

### Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Item](actions/create-item.md) | create |  |
| [Create Sub Item](actions/create-sub-item.md) | create | Creates a new subitem in Monday. |
| [Get All SubItems Of Of an Item by Item's Column Value](actions/get-all-sub-items-of-of-an-item-by-items-column-value.md) | read | Retrieves items and their subitems from a Monday board by column value. |
| [Get Board Items](actions/get-board-items.md) | read |  |
| [Get Board Items by Column Value](actions/get-board-items-by-column-value.md) | read |  |
| [Get Board Items with Sub Items](actions/get-board-items-sub-items.md) | read | Retrieves board items and subitems from a Monday board. |
| [Get Item Details](actions/get-item-details.md) | read |  |
| [Get Item Details with Connect Board Item ID's](actions/get-item-details-with-connect-board-item-i-ds.md) | read | Retrieves item details and linked board items from Monday. |
| [Search In Board With Item Name](actions/search-in-board-with-item-name.md) | read | Finds a board item in Monday by name. |
| [Update Multiple Column Values](actions/update-multiple-column-values.md) | update |  |
| [Update Payment Status](actions/update-payment-status.md) | update |  |
| [Update Payment Status Sub-Item](actions/update-payment-status-sub-item.md) | update |  |

### Notifications

| Action | Operation | Description |
| --- | --- | --- |
| [Send Notifications](actions/send-notifications.md) | create | Sends a notification to a user in Monday. |

### Updates

| Action | Operation | Description |
| --- | --- | --- |
| [Create Update Record](actions/create-update-record.md) | create |  |
| [Delete Update Record](actions/delete-update-record.md) | delete |  |

