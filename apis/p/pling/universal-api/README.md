# <img src="https://images.mindcloud.co/apps/icons/captura-de-tela-2026-05-04-as-14_1777914637897.png" alt="Pling logo" width="28" height="28"> Pling: Universal API

Access public Pling content, category, license, recommendation, comment, event, and OCS configuration data through Pling's Open Collaboration Services API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/pling/latest
- **Actions:** 10
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.pling.com
- **Vendor API docs:** https://www.opendesktop.org/ocs-api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get API Configuration](actions/get-api-configuration.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pling/actions/get-api-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (10)

### Content

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content](actions/get-content.md) | read | Retrieves public content details from Pling. |
| [List Content](actions/list-content.md) | read | Retrieves public content listings from Pling. |
| [List Content By Category](actions/list-content-by-category.md) | read | Retrieves public content from Pling by category. |
| [List Content By User](actions/list-content-by-user.md) | read | Retrieves public content from Pling by username. |
| [List Popular Content](actions/list-popular-content.md) | read | Retrieves popular public content from Pling. |
| [Search Content](actions/search-content.md) | read | Finds public content in Pling by search text. |

### Content Category

| Action | Operation | Description |
| --- | --- | --- |
| [List Content Categories](actions/list-content-categories.md) | read | Retrieves public content categories from Pling. |

### Content Comment

| Action | Operation | Description |
| --- | --- | --- |
| [List Content Comments](actions/list-content-comments.md) | read | Retrieves public content comments from Pling. |

### Content Download

| Action | Operation | Description |
| --- | --- | --- |
| [Get Content Download](actions/get-content-download.md) | read | Retrieves a content download URL from Pling. |

### Ocs Configuration

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Configuration](actions/get-api-configuration.md) | read | Retrieves OCS API configuration details from Pling. |

