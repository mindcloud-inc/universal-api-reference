# <img src="https://images.mindcloud.co/apps/icons/pro-backup_1775851502868.png" alt="ProBackup logo" width="28" height="28"> ProBackup: Universal API

ProBackup is a SaaS backup and restore platform for cloud apps. Verified external API evidence currently shows a narrow Make.com API-key surface plus a richer authenticated product API used by the web app.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/proBackup/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.probackup.io
- **Vendor API docs:** https://apps.make.com/pro-backup

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Platforms](actions/list-platforms.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proBackup/actions/list-platforms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (1)

### Platform

| Action | Operation | Description |
| --- | --- | --- |
| [List Platforms](actions/list-platforms.md) | read | Retrieves active backup platforms from ProBackup. |

