# <img src="https://images.mindcloud.co/apps/icons/tolstoy_1774976712420.png" alt="Tolstoy logo" width="28" height="28"> Tolstoy: Universal API

AI commerce platform for interactive video, shoppable content, and onsite shopping experiences.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/tolstoy/latest
- **Category:** Commerce
- **Actions:** 7
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.gotolstoy.com/
- **Vendor API docs:** https://developers.gotolstoy.com/welcome

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Videos](actions/list-videos.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tolstoy/actions/list-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (7)

### Project

| Action | Operation | Description |
| --- | --- | --- |
| [Create Project](actions/create-project.md) | create | Creates a new project in Tolstoy. |
| [Get Project](actions/get-project.md) | read | Retrieves a specific project from Tolstoy. |

### Video

| Action | Operation | Description |
| --- | --- | --- |
| [Create Video by URL](actions/create-video-by-url.md) | create | Creates a new video in Tolstoy from a URL. |
| [List Videos](actions/list-videos.md) | read | Retrieves all video records from Tolstoy. |

### Webhook

| Action | Operation | Description |
| --- | --- | --- |
| [Add Webhook](actions/add-webhook.md) | create | Creates a new webhook in Tolstoy. |
| [Delete Webhook](actions/delete-webhook.md) | delete | Deletes an existing webhook from Tolstoy. |
| [List Webhooks](actions/list-webhooks.md) | read | Retrieves all webhook records from Tolstoy. |

