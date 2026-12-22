# <img src="https://images.mindcloud.co/apps/icons/docu-potion_1775837969397.png" alt="DocuPotion logo" width="28" height="28"> DocuPotion: Universal API

Create templates and generate PDF documents from your data

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/docuPotion/latest
- **Actions:** 8
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://docupotion.com
- **Vendor API docs:** https://docupotion.com/api-docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account](actions/get-account.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPotion/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (8)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account](actions/get-account.md) | read |  |

### Document

| Action | Operation | Description |
| --- | --- | --- |
| [Create Document](actions/create-document.md) | create |  |
| [Create Document to Connected S3](actions/create-document-to-connected-s3.md) | create |  |
| [Create PDF Base64](actions/create-pdf-base64.md) | create |  |
| [Create PDF URL](actions/create-pdf-url.md) | create |  |
| [Create PNG Base64](actions/create-png-base64.md) | create |  |
| [Create PNG URL](actions/create-png-url.md) | create |  |

### Template

| Action | Operation | Description |
| --- | --- | --- |
| [List Templates](actions/list-templates.md) | read |  |

