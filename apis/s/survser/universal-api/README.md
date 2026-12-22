# <img src="https://images.mindcloud.co/apps/icons/survser_1775658271794.png" alt="Survser logo" width="28" height="28"> Survser: Universal API

Survser public API wrapper for listing surveys and survey responses via query-string API key authentication.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/survser/latest
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://survser.com
- **Vendor API docs:** https://docs.survser.com/docs/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Surveys](actions/list-surveys.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/survser/actions/list-surveys/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Unknown Objects

| Action | Operation | Description |
| --- | --- | --- |
| [List Survey Responses](actions/list-survey-responses.md) | read |  |
| [List Surveys](actions/list-surveys.md) | read |  |

