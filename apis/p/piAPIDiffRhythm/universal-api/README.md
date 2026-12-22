# <img src="https://images.mindcloud.co/apps/icons/pi-api_1777065266436.png" alt="PiAPI/DiffRhythm logo" width="28" height="28"> PiAPI/DiffRhythm: Universal API

Create DiffRhythm music-generation tasks, upload reference audio for style guidance, and check PiAPI task and account status.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/piAPIDiffRhythm/latest
- **Category:** Artificial Intelligence / AI / ML
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://piapi.ai
- **Vendor API docs:** https://piapi.ai/docs/diffrhythm-api/create-task

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [PiAPI Account Info](actions/piapi-account-info.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIDiffRhythm/actions/piapi-account-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [File Upload API](actions/file-upload-api.md) | create | Creates a temporary file upload in PiAPI/DiffRhythm. |

### Organizations

| Action | Operation | Description |
| --- | --- | --- |
| [PiAPI Account Info](actions/piapi-account-info.md) | read | Retrieves your account information from PiAPI/DiffRhythm. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Generate Audio](actions/generate-audio.md) | create | Creates a DiffRhythm audio task in PiAPI/DiffRhythm. |
| [Get Task](actions/get-task.md) | read | Retrieves a DiffRhythm task from PiAPI/DiffRhythm. |
| [Task List Info](actions/task-list-info.md) | read | Retrieves active task information from PiAPI/DiffRhythm. |
| [User Task History](actions/user-task-history.md) | read | Retrieves your task history from PiAPI/DiffRhythm. |

