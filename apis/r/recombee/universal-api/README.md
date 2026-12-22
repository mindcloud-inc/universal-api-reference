# <img src="https://images.mindcloud.co/apps/icons/recombee_1776265462140.png" alt="Recombee logo" width="28" height="28"> Recombee: Universal API

Recombee integration with HMAC-signed API key auth and database-scoped REST endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/recombee/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.recombee.com
- **Vendor API docs:** https://docs.recombee.com/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Items](actions/list-items.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recombee/actions/list-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Batch Result

| Action | Operation | Description |
| --- | --- | --- |
| [Batch](actions/batch.md) | create | Creates a batch request in Recombee. |

### Bookmark Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Bookmark](actions/add-bookmark.md) | create | Creates a bookmark event in Recombee. |

### Bulk Item Update Result

| Action | Operation | Description |
| --- | --- | --- |
| [Update More Items](actions/update-more-items.md) | update | Updates multiple items in your Recombee catalog. |

### Cart Addition Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Cart Addition](actions/add-cart-addition.md) | create | Creates a cart addition event in Recombee. |

### Detail View Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Detail View](actions/add-detail-view.md) | create | Creates a detail view event in Recombee. |

### Item

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item](actions/add-item.md) | create | Creates a new item in Recombee. |
| [Get Item Values](actions/get-item-values.md) | read | Retrieves values for an item from Recombee. |
| [List Items](actions/list-items.md) | read | Retrieves items from your Recombee catalog. |
| [Set Item Values](actions/set-item-values.md) | update | Updates values for an item in Recombee. |

### Item Property

| Action | Operation | Description |
| --- | --- | --- |
| [Add Item Property](actions/add-item-property.md) | create | Creates a new item property in Recombee. |
| [Get Item Property Info](actions/get-item-property-info.md) | read | Retrieves details for an item property in Recombee. |
| [List Item Properties](actions/list-item-properties.md) | read | Retrieves item properties from your Recombee database. |

### Purchase Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Purchase](actions/add-purchase.md) | create | Creates a purchase event in Recombee. |

### Rating Event

| Action | Operation | Description |
| --- | --- | --- |
| [Add Rating](actions/add-rating.md) | create | Creates a rating event in Recombee. |

### Recommendation

| Action | Operation | Description |
| --- | --- | --- |
| [Recommend Items to Item](actions/recommend-items-to-item.md) | read | Retrieves item recommendations for an item from Recombee. |
| [Recommend Items to User](actions/recommend-items-to-user.md) | read | Retrieves item recommendations for a user from Recombee. |

### Search Result

| Action | Operation | Description |
| --- | --- | --- |
| [Search Items](actions/search-items.md) | read | Searches items for a user in Recombee. |

### Series

| Action | Operation | Description |
| --- | --- | --- |
| [Add Series](actions/add-series.md) | create | Creates a new series in Recombee. |
| [Insert to Series](actions/insert-to-series.md) | create | Adds items to a series in Recombee. |
| [List Series](actions/list-series.md) | read | Retrieves series from your Recombee database. |

### Series Item

| Action | Operation | Description |
| --- | --- | --- |
| [List Series Items](actions/list-series-items.md) | read | Retrieves items from a Recombee series. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Add User](actions/add-user.md) | create | Creates a new user in Recombee. |
| [Get User Values](actions/get-user-values.md) | read | Retrieves values for a user from Recombee. |
| [List Users](actions/list-users.md) | read | Retrieves users from your Recombee database. |
| [Set User Values](actions/set-user-values.md) | update | Updates values for a user in Recombee. |

### User Merge Result

| Action | Operation | Description |
| --- | --- | --- |
| [Merge Users](actions/merge-users.md) | update | Merges one user into another in Recombee. |

### User Property

| Action | Operation | Description |
| --- | --- | --- |
| [Add User Property](actions/add-user-property.md) | create | Creates a new user property in Recombee. |
| [Get User Property Info](actions/get-user-property-info.md) | read | Retrieves details for a user property in Recombee. |
| [List User Properties](actions/list-user-properties.md) | read | Retrieves user properties from your Recombee database. |

### View Portion Event

| Action | Operation | Description |
| --- | --- | --- |
| [Set View Portion](actions/set-view-portion.md) | create | Creates a view portion event in Recombee. |

