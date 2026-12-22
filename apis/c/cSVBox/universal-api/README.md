# <img src="https://images.mindcloud.co/apps/icons/csvbox-logo_1781649270692.png" alt="CSVBox logo" width="28" height="28"> CSVBox: Universal API

Import CSV and spreadsheet data into your app with embeddable CSVBox importers and automated destination delivery.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/cSVBox/latest
- **Category:** Productivity / Forms & Surveys
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://csvbox.io/
- **Vendor API docs:** https://help.csvbox.io/advanced-installation

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Verify Connection](actions/verify-connection.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cSVBox/actions/verify-connection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (3)

### Connected User

| Action | Operation | Description |
| --- | --- | --- |
| [Verify Connection](actions/verify-connection.md) | read |  |

### Import Job

| Action | Operation | Description |
| --- | --- | --- |
| [Submit File From Public URL](actions/submit-file-from-public-url.md) | create |  |
| [Upload File](actions/upload-file.md) | create |  |

