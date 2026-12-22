# <img src="https://images.mindcloud.co/apps/icons/convertio_1775845258071.png" alt="Convertio logo" width="28" height="28"> Convertio: Universal API

Convert files and extract OCR text with the Convertio API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/convertio/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 6
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://convertio.co
- **Vendor API docs:** https://developers.convertio.co/api/docs/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Conversions](actions/list-conversions.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertio/actions/list-conversions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (6)

### Conversion

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Conversion](actions/delete-conversion.md) | delete | Deletes or cancels a conversion from Convertio. |
| [Get Conversion Status](actions/get-conversion-status.md) | read | Retrieves a conversion status from Convertio. |
| [Get Result File Content](actions/get-result-file-content.md) | read | Retrieves converted file content from Convertio. |
| [List Conversions](actions/list-conversions.md) | read | Retrieves conversions and statuses from Convertio. |
| [Start Conversion](actions/start-conversion.md) | create | Starts a conversion in Convertio. |
| [Upload Conversion File](actions/upload-conversion-file.md) | update | Uploads a file for a conversion in Convertio. |

