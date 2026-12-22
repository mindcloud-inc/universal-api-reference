# <img src="https://images.mindcloud.co/apps/icons/pi-apiskyreels_1776102664394.png" alt="PiAPI/Skyreels logo" width="28" height="28"> PiAPI/Skyreels: Universal API

Create Skyreels video tasks and get task results

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPISkyreels/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs/overview

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Info](actions/get-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPISkyreels/actions/get-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Other

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Info](actions/get-account-info.md) | read | Retrieves information about your PiAPI account. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Create Skyreels Task](actions/create-skyreels-task.md) | create | Creates a new Skyreels task in PiAPI. |
| [Get Skyreels Task](actions/get-skyreels-task.md) | read | Retrieves a Skyreels task by ID from PiAPI. |

