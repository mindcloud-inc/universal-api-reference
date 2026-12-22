# <img src="https://images.mindcloud.co/apps/icons/favicon-docs-logrocket-com-48x48_1778074164408.png" alt="LogRocket logo" width="28" height="28"> LogRocket: Universal API

LogRocket provides session replay, product analytics, issue tracking, and Galileo AI summaries for web and mobile application behavior.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/logRocket/latest
- **Category:** IT Operations / Observability
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://logrocket.com
- **Vendor API docs:** https://docs.logrocket.com/docs/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Highlights Result](actions/get-highlights-result.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logRocket/actions/get-highlights-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "highlights request id"
  }
}'
```

## Actions (3)

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [Get Highlights Result](actions/get-highlights-result.md) | read |  |
| [Request User Highlights](actions/request-user-highlights.md) | create |  |

### Users

| Action | Operation | Description |
| --- | --- | --- |
| [Update User Information](actions/update-user-information.md) | update |  |

