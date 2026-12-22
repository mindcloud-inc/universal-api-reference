# <img src="https://images.mindcloud.co/apps/icons/figma_1772206602324.png" alt="Figma logo" width="28" height="28"> Figma: Universal API

Design interfaces, prototype flows, collaborate with teams, and ship products.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/figma/latest
- **Actions:** 21
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.figma.com/
- **Vendor API docs:** https://developers.figma.com/docs/rest-api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/figma/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (21)

### Comment

| Action | Operation | Description |
| --- | --- | --- |
| [Create File Comment](actions/create-file-comment.md) | create | Creates a new comment in a Figma file. |

### Comments

| Action | Operation | Description |
| --- | --- | --- |
| [List File Comments](actions/list-file-comments.md) | read | Retrieves comments from a Figma file. |

### Component

| Action | Operation | Description |
| --- | --- | --- |
| [Get Component](actions/get-component.md) | read | Retrieves a component from Figma by key. |

### Component Set

| Action | Operation | Description |
| --- | --- | --- |
| [Get Component Set](actions/get-component-set.md) | read | Retrieves a component set from Figma by key. |

### Component Sets

| Action | Operation | Description |
| --- | --- | --- |
| [List File Component Sets](actions/list-file-component-sets.md) | read | Retrieves component sets from a Figma file. |

### Components

| Action | Operation | Description |
| --- | --- | --- |
| [List File Components](actions/list-file-components.md) | read | Retrieves components from a Figma file. |

### Dev Resource

| Action | Operation | Description |
| --- | --- | --- |
| [List File Dev Resources](actions/list-file-dev-resources.md) | read | Retrieves dev resources from a Figma file. |

### File

| Action | Operation | Description |
| --- | --- | --- |
| [Get File](actions/get-file.md) | read | Retrieves a Figma file by key. |

### File Images

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Images](actions/get-file-images.md) | read | Retrieves image fills from a Figma file. |

### File Nodes

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Nodes](actions/get-file-nodes.md) | read | Retrieves nodes from a Figma file by ID. |

### File Versions

| Action | Operation | Description |
| --- | --- | --- |
| [List File Versions](actions/list-file-versions.md) | read | Retrieves version history from a Figma file. |

### Rendered Images

| Action | Operation | Description |
| --- | --- | --- |
| [Get Rendered Images](actions/get-rendered-images.md) | read | Retrieves rendered images from a Figma file. |

### Style

| Action | Operation | Description |
| --- | --- | --- |
| [Get Style](actions/get-style.md) | read | Retrieves a style from Figma by key. |

### Styles

| Action | Operation | Description |
| --- | --- | --- |
| [List File Styles](actions/list-file-styles.md) | read | Retrieves styles from a Figma file. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the authenticated user from Figma. |

### Variable

| Action | Operation | Description |
| --- | --- | --- |
| [Get Local Variables](actions/get-local-variables.md) | read | Retrieves local variables from a Figma file. |
| [Get Published Variables](actions/get-published-variables.md) | read | Retrieves published variables from a Figma file. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Create Webhook](actions/create-webhook.md) | create | Creates a new webhook in Figma. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Figma. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves webhooks from Figma. |
| [Update Webhook](actions/update-webhook.md) | update | Updates an existing webhook in Figma. |

