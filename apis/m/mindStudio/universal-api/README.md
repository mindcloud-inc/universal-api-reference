# <img src="https://images.mindcloud.co/apps/icons/mind-studio_1774381623870.png" alt="MindStudio logo" width="28" height="28"> MindStudio: Universal API

Run, embed, and integrate MindStudio AI agents

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/mindStudio/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://app.mindstudio.ai
- **Vendor API docs:** https://university.mindstudio.ai/docs/developers/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Load App](actions/load-app.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindStudio/actions/load-app/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### App

| Action | Operation | Description |
| --- | --- | --- |
| [Load App](actions/load-app.md) | read | Retrieves app details from MindStudio. |

### App Run

| Action | Operation | Description |
| --- | --- | --- |
| [Run App](actions/run-app.md) | create | Runs an app in MindStudio. |

### Signed Access Url

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Signed Access URL](actions/generate-signed-access-url.md) | create | Creates a signed access URL for a MindStudio agent. |

