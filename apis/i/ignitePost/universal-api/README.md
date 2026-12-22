# <img src="https://images.mindcloud.co/apps/icons/images_1774903014323.jpeg" alt="IgnitePost logo" width="28" height="28"> IgnitePost: Universal API

Create, preview, and track handwritten card orders

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ignitePost/latest
- **Category:** Marketing
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.ignitepost.com
- **Vendor API docs:** https://dashboard.ignitepost.com/api-documentation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Authenticate](actions/authenticate.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ignitePost/actions/authenticate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Default Image

| Action | Operation | Description |
| --- | --- | --- |
| [List Default Images](actions/list-default-images.md) | read | Retrieves available default images from IgnitePost. |

### Font

| Action | Operation | Description |
| --- | --- | --- |
| [List Fonts](actions/list-fonts.md) | read | Retrieves available handwriting fonts from IgnitePost. |

### Insert

| Action | Operation | Description |
| --- | --- | --- |
| [List Inserts](actions/list-inserts.md) | read | Retrieves available gift card inserts from IgnitePost. |

### Letter Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Letter Templates](actions/list-letter-templates.md) | read | Retrieves available letter templates from IgnitePost. |

### Note

| Action | Operation | Description |
| --- | --- | --- |
| [Preview Note](actions/preview-note.md) | read | Retrieves preview image URLs for a note in IgnitePost. |

### Order

| Action | Operation | Description |
| --- | --- | --- |
| [Create Order](actions/create-order.md) | create | Creates a new order in IgnitePost. |
| [Retrieve Order](actions/retrieve-order.md) | read | Retrieves an existing order from IgnitePost. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Authenticate](actions/authenticate.md) | read | Tests your IgnitePost authentication and returns your account email. |

