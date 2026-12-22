# <img src="https://images.mindcloud.co/apps/icons/fleetworthy_1788529777637.png" alt="Fleetworthy logo" width="28" height="28"> Fleetworthy: Universal API

Manage driver compliance records, regulated documents, and related files in Fleetworthy.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fleetworthy/latest
- **Category:** IT Operations / Security & Compliance
- **Actions:** 33
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.fleetworthy.com
- **Vendor API docs:** https://developer.fleetworthy.com/api-details

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Person Metadata](actions/get-person-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fleetworthy/actions/get-person-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (33)

### Access Tokens

| Action | Operation | Description |
| --- | --- | --- |
| [Generate User Token](actions/generate-user-token.md) | create |  |

### Assets

| Action | Operation | Description |
| --- | --- | --- |
| [Get Asset](actions/get-asset.md) | read |  |
| [Get Asset Client Metadata](actions/get-asset-client-metadata.md) | read |  |
| [Get Asset Import Progress](actions/get-asset-import-progress.md) | read |  |
| [Get Asset Import Schema](actions/get-asset-import-schema.md) | read |  |
| [Get Asset Metadata](actions/get-asset-metadata.md) | read |  |
| [Get Asset Procurement Information](actions/get-asset-procurement-information.md) | read |  |
| [Get Asset Schema](actions/get-asset-schema.md) | read |  |
| [Get Asset Specification](actions/get-asset-specification.md) | read |  |
| [List Asset Specification History](actions/list-asset-specification-history.md) | read |  |

### Documents

| Action | Operation | Description |
| --- | --- | --- |
| [Create Person Regulated Document](actions/create-person-regulated-document.md) | create |  |
| [Get Asset Document](actions/get-asset-document.md) | read |  |
| [Get Asset Document Schema](actions/get-asset-document-schema.md) | read |  |
| [Get People Client Metadata](actions/get-people-client-metadata.md) | read |  |
| [Get Person File Info](actions/get-person-file-info.md) | read |  |
| [Get Person Metadata](actions/get-person-metadata.md) | read |  |
| [List Person Company Documents](actions/list-person-company-documents.md) | read |  |
| [List Person Regulated Documents](actions/list-person-regulated-documents.md) | read |  |
| [Search Regulated Documents](actions/search-regulated-documents.md) | read |  |
| [Upload Person File](actions/upload-person-file.md) | create |  |

### Employees

| Action | Operation | Description |
| --- | --- | --- |
| [Get People Import Progress](actions/get-people-import-progress.md) | read |  |
| [Get Person](actions/get-person.md) | read |  |
| [Search People](actions/search-people.md) | read |  |

### Files

| Action | Operation | Description |
| --- | --- | --- |
| [Download Asset File](actions/download-asset-file.md) | read |  |
| [Download Latest Report](actions/download-latest-report.md) | read |  |
| [Download Person File](actions/download-person-file.md) | read |  |
| [Download Report File](actions/download-report-file.md) | read |  |
| [Get Asset File Info](actions/get-asset-file-info.md) | read |  |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Get API Health](actions/get-api-health.md) | read |  |

### Notes

| Action | Operation | Description |
| --- | --- | --- |
| [List Asset Document Notes](actions/list-asset-document-notes.md) | read |  |
| [List Asset Notes](actions/list-asset-notes.md) | read |  |

### Reports

| Action | Operation | Description |
| --- | --- | --- |
| [List Report Runs](actions/list-report-runs.md) | read |  |
| [List Reporting Configurations](actions/list-reporting-configurations.md) | read |  |

