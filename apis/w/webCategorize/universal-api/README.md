# <img src="https://images.mindcloud.co/apps/icons/images-23_1776776026865.png" alt="WebCategorize logo" width="28" height="28"> WebCategorize: Universal API

WebCategorize classifies URLs and supplied web content in real time using documented REST endpoints for URL categorization, content categorization, tags, feedback, and API key management.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/webCategorize/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 12
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://webcategorize.com/
- **Vendor API docs:** https://webcategorize.com/api/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List URL Tags](actions/list-url-tags.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webCategorize/actions/list-url-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (12)

### Api Key

| Action | Operation | Description |
| --- | --- | --- |
| [Create API Key](actions/create-api-key.md) | create |  |
| [List API Keys](actions/list-api-keys.md) | read |  |

### Content Categorization

| Action | Operation | Description |
| --- | --- | --- |
| [Categorize Content](actions/categorize-content.md) | create |  |
| [List Content Categorizations](actions/list-content-categorizations.md) | read |  |
| [Retrieve Content Categorization](actions/retrieve-content-categorization.md) | read |  |

### Content Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Add Content Feedback](actions/add-content-feedback.md) | create |  |

### Content Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List Content Tags](actions/list-content-tags.md) | read |  |

### Url Categorization

| Action | Operation | Description |
| --- | --- | --- |
| [Categorize URL](actions/categorize-url.md) | create |  |
| [List URL Categorizations](actions/list-url-categorizations.md) | read |  |
| [Retrieve URL Categorization](actions/retrieve-url-categorization.md) | read |  |

### Url Feedback

| Action | Operation | Description |
| --- | --- | --- |
| [Add URL Feedback](actions/add-url-feedback.md) | create |  |

### Url Tag

| Action | Operation | Description |
| --- | --- | --- |
| [List URL Tags](actions/list-url-tags.md) | read |  |

