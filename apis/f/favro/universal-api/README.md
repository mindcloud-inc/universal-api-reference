# <img src="https://images.mindcloud.co/apps/icons/favro_1775769580591.png" alt="Favro logo" width="28" height="28"> Favro: Universal API

Plan work, manage boards, roadmaps, cards, and collaboration workflows in Favro.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/favro/latest
- **Category:** Productivity / Project Management
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.favro.com/
- **Vendor API docs:** https://favro.com/developer/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Organizations](actions/get-organizations.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/favro/actions/get-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (20)

### Backlog Items

| Action | Operation | Description |
| --- | --- | --- |
| [Create Card](actions/create-card.md) | create | Creates a new card in Favro. |
| [Delete Card](actions/delete-card.md) | delete | Deletes an existing card from Favro. |
| [Get All Cards](actions/get-all-cards.md) | read | Retrieves cards from Favro. |
| [Get Card](actions/get-card.md) | read | Retrieves a card from Favro by card ID. |
| [Update Card](actions/update-card.md) | update | Updates an existing card in Favro. |

### Boards

| Action | Operation | Description |
| --- | --- | --- |
| [Create Widget](actions/create-widget.md) | create | Creates a new widget in Favro. |
| [Delete Widget](actions/delete-widget.md) | delete | Deletes an existing widget from Favro. |
| [Get All Widgets](actions/get-all-widgets.md) | read | Retrieves widgets from Favro. |
| [Get Widget](actions/get-widget.md) | read | Retrieves a widget from Favro by widget ID. |
| [Update Widget](actions/update-widget.md) | update | Updates an existing widget in Favro. |

### Collections

| Action | Operation | Description |
| --- | --- | --- |
| [Create Collection](actions/create-collection.md) | create | Creates a new collection in Favro. |
| [Delete Collection](actions/delete-collection.md) | delete | Deletes an existing collection from Favro. |
| [Get All Collections](actions/get-all-collections.md) | read | Retrieves collections from Favro. |
| [Get Collection](actions/get-collection.md) | read | Retrieves a collection from Favro by collection ID. |
| [Update Collection](actions/update-collection.md) | update | Updates an existing collection in Favro. |

### Columns

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Columns](actions/get-all-columns.md) | read | Retrieves columns from Favro. |
| [Get Column](actions/get-column.md) | read | Retrieves a column from Favro by column ID. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [Get Organizations](actions/get-organizations.md) | read | Retrieves organizations from Favro. |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Users](actions/get-all-users.md) | read | Retrieves users from Favro. |
| [Get User](actions/get-user.md) | read | Retrieves a user from Favro by user ID. |

