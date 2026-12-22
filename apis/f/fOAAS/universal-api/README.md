# <img src="https://images.mindcloud.co/apps/icons/f-oaas_1785420632447.png" alt="FOAAS logo" width="28" height="28"> FOAAS: Universal API

Generate FOAAS profanity-laced messages. This integration intentionally exposes offensive content; use it only where appropriate.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fOAAS/latest
- **Actions:** 5
- **OpenAPI specification:** [openapi.json](openapi.json)

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Asshole](actions/asshole.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fOAAS/actions/asshole/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": "string"
  }
}'
```

## Actions (5)

### Message

| Action | Operation | Description |
| --- | --- | --- |
| [Asshole](actions/asshole.md) | read |  |
| [Back Off](actions/back-off.md) | read |  |
| [Get Version](actions/get-version.md) | read |  |
| [Random Message](actions/random-message.md) | read |  |

### Operation

| Action | Operation | Description |
| --- | --- | --- |
| [List Operations](actions/list-operations.md) | read |  |

