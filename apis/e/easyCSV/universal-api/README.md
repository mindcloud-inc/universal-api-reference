# <img src="https://images.mindcloud.co/apps/icons/easy-csv_1773766778448.png" alt="EasyCSV logo" width="28" height="28"> EasyCSV: Universal API

Upload CSV, XLSX, and Google Sheets data into EasyCSV workflows, trigger hosted imports, and generate CSV files from JSON via EasyCSV webhook endpoints.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/easyCSV/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.easycsv.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Generate CSV File](actions/generate-csv-file.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyCSV/actions/generate-csv-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "generatorId": "string",
    "data": "string"
  }
}'
```

## Actions (2)

### Csv File

| Action | Operation | Description |
| --- | --- | --- |
| [Generate CSV File](actions/generate-csv-file.md) | create | Creates a CSV file in EasyCSV from JSON data. |

### Sheet Import

| Action | Operation | Description |
| --- | --- | --- |
| [Import CSV File From URL](actions/import-csv-file-from-url.md) | create | Imports a CSV file into EasyCSV from a public URL. |

