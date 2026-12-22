# <img src="https://images.mindcloud.co/apps/icons/rendi_1775148542648.png" alt="Rendi logo" width="28" height="28"> Rendi: Universal API

Run FFmpeg and FFprobe jobs through Rendi's cloud API with asynchronous polling and hosted file outputs.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/rendi/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.rendi.dev
- **Vendor API docs:** https://docs.rendi.dev/api-reference/introduction

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List FFmpeg Commands](actions/list-f-fmpeg-commands.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rendi/actions/list-f-fmpeg-commands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (8)

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | delete | Deletes a stored file from Rendi. |
| [Delete Files in Bulk](actions/delete-files-in-bulk.md) | delete | Deletes multiple stored files from Rendi. |
| [Get File](actions/get-file.md) | read | Retrieves a stored file from Rendi. |
| [List Stored Files](actions/list-stored-files.md) | read | Retrieves stored account files from Rendi. |

### Tasks

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Command Files](actions/delete-command-files.md) | delete | Deletes stored output files for a command in Rendi. |
| [List FFmpeg Commands](actions/list-f-fmpeg-commands.md) | read | Retrieves submitted FFmpeg commands from Rendi. |
| [Poll FFmpeg Command](actions/poll-f-fmpeg-command.md) | read | Retrieves the status of an FFmpeg command in Rendi. |
| [Run FFmpeg Command](actions/run-f-fmpeg-command.md) | create | Submits an FFmpeg command for processing in Rendi. |

