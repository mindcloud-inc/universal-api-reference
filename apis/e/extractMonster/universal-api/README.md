# <img src="https://images.mindcloud.co/apps/icons/extract-monster_1775825010390.png" alt="Extract Monster logo" width="28" height="28"> Extract Monster: Universal API

AI-powered document and media extraction API for extracting structured data from files, raw bytes, and text using optional JSON schemas.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/extractMonster/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://extract.monster
- **Vendor API docs:** https://extract.monster/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Current User](actions/get-current-user.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extractMonster/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Byte Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data From Bytes](actions/extract-data-from-bytes.md) | read | Extracts structured data from file bytes in Extract Monster. |

### Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data From Text](actions/extract-data-from-text.md) | read | Extracts structured data from text in Extract Monster. |

### File Extraction

| Action | Operation | Description |
| --- | --- | --- |
| [Extract Data From File](actions/extract-data-from-file.md) | read | Extracts structured data from a file in Extract Monster. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves health status from Extract Monster. |

### Service

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Info](actions/get-api-info.md) | read | Retrieves API information from Extract Monster. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [Get Current User](actions/get-current-user.md) | read | Retrieves the current user from Extract Monster. |

