# FTP: Universal API

FTP through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/ftp/latest
- **Actions:** 1
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor API docs:** https://www.npmjs.com/package/ftp

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Delete File](actions/delete-file.md):

```bash
curl -X DELETE "https://connect.mindcloud.co/v1/universal/ftp/latest/actions/delete-file?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (1)

### Files

| Action | Method | Description |
| --- | --- | --- |
| [Delete File](actions/delete-file.md) | DELETE |  |

