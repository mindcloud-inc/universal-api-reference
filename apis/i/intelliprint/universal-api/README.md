# <img src="https://images.mindcloud.co/apps/icons/intelliprint-favicon_1775059587469.png" alt="Intelliprint logo" width="28" height="28"> Intelliprint: Universal API

Send letters, postcards, mailing lists, and reusable print backgrounds through the Intelliprint API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/intelliprint/latest
- **Actions:** 20
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://intelliprint.net
- **Vendor API docs:** https://docs.intelliprint.net/api

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Backgrounds](actions/list-backgrounds.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intelliprint/actions/list-backgrounds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (20)

### Background

| Action | Operation | Description |
| --- | --- | --- |
| [Create Background](actions/create-background.md) | create |  |
| [Delete Background](actions/delete-background.md) | delete |  |
| [List Backgrounds](actions/list-backgrounds.md) | read |  |
| [Retrieve Background](actions/retrieve-background.md) | read |  |
| [Update Background](actions/update-background.md) | update |  |

### Mailing List

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailing List](actions/create-mailing-list.md) | create |  |
| [Delete Mailing List](actions/delete-mailing-list.md) | delete |  |
| [List Mailing Lists](actions/list-mailing-lists.md) | read |  |
| [Retrieve Mailing List](actions/retrieve-mailing-list.md) | read |  |
| [Update Mailing List](actions/update-mailing-list.md) | update |  |

### Mailing List Recipient

| Action | Operation | Description |
| --- | --- | --- |
| [Create Mailing List Recipient](actions/create-mailing-list-recipient.md) | create |  |
| [Delete Mailing List Recipient](actions/delete-mailing-list-recipient.md) | delete |  |
| [List Mailing List Recipients](actions/list-mailing-list-recipients.md) | read |  |
| [Retrieve Mailing List Recipient](actions/retrieve-mailing-list-recipient.md) | read |  |
| [Update Mailing List Recipient](actions/update-mailing-list-recipient.md) | update |  |

### Print Job

| Action | Operation | Description |
| --- | --- | --- |
| [Create Print Job](actions/create-print-job.md) | create |  |
| [Delete Print Job](actions/delete-print-job.md) | delete |  |
| [List Print Jobs](actions/list-print-jobs.md) | read |  |
| [Retrieve Print Job](actions/retrieve-print-job.md) | read |  |
| [Update Print Job](actions/update-print-job.md) | update |  |

