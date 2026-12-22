# <img src="https://images.mindcloud.co/apps/icons/dromo_1775064126866.png" alt="Dromo logo" width="28" height="28"> Dromo: Universal API

Manage Dromo imports, uploads, schemas, and SFTP automation

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dromo/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 25
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://dromo.io
- **Vendor API docs:** https://developer.dromo.io/api-reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Import Schemas](actions/list-import-schemas.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dromo/actions/list-import-schemas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (25)

### Headless Import

| Action | Operation | Description |
| --- | --- | --- |
| [Create Headless Import](actions/create-headless-import.md) | create | Creates a new headless import in Dromo. |
| [Delete Headless Import](actions/delete-headless-import.md) | delete | Deletes a headless import from Dromo. |
| [Get Presigned Download URL for Headless Import Data](actions/get-presigned-download-url-for-headless-import-data.md) | read | Retrieves a presigned download URL for headless import data from Dromo. |
| [List Headless Imports](actions/list-headless-imports.md) | read | Retrieves all headless imports from Dromo. |
| [Retrieve Headless Import](actions/retrieve-headless-import.md) | read | Retrieves a headless import from Dromo. |

### Import Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Create Import Schema](actions/create-import-schema.md) | create | Creates a new import schema in Dromo. |
| [Delete Import Schema](actions/delete-import-schema.md) | delete | Deletes an existing import schema from Dromo. |
| [Get Import Schema](actions/get-import-schema.md) | read | Retrieves an import schema from Dromo. |
| [List Import Schemas](actions/list-import-schemas.md) | read | Retrieves all import schemas from Dromo. |
| [Update Import Schema](actions/update-import-schema.md) | update | Updates an existing import schema in Dromo. |

### Sftp Connector

| Action | Operation | Description |
| --- | --- | --- |
| [Create SFTP Connector](actions/create-sftp-connector.md) | create | Creates a new SFTP connector in Dromo. |
| [Delete SFTP Connector](actions/delete-sftp-connector.md) | delete | Deletes an existing SFTP connector from Dromo. |
| [List SFTP Connectors](actions/list-sftp-connectors.md) | read | Retrieves all SFTP connectors from Dromo. |
| [Retrieve SFTP Connector](actions/retrieve-sftp-connector.md) | read | Retrieves an SFTP connector from Dromo. |
| [Update SFTP Connector](actions/update-sftp-connector.md) | update | Updates an existing SFTP connector in Dromo. |

### Sftp Credential

| Action | Operation | Description |
| --- | --- | --- |
| [Create SFTP Credentials](actions/create-sftp-credentials.md) | create | Creates new SFTP credentials in Dromo. |
| [Delete SFTP Credentials](actions/delete-sftp-credentials.md) | delete | Deletes existing SFTP credentials from Dromo. |
| [List SFTP Credentials](actions/list-sftp-credentials.md) | read | Retrieves all SFTP credentials from Dromo. |
| [Retrieve SFTP Credentials](actions/retrieve-sftp-credentials.md) | read | Retrieves SFTP credential details from Dromo. |
| [Test SFTP Connection](actions/test-sftp-connection.md) | read | Tests an SFTP credential connection in Dromo. |
| [Update SFTP Credentials](actions/update-sftp-credentials.md) | update | Updates existing SFTP credentials in Dromo. |

### Upload

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Upload Permanently](actions/delete-upload-permanently.md) | delete | Deletes an upload permanently from Dromo. |
| [Get Presigned Download URL for Upload Data](actions/get-presigned-download-url-for-upload-data.md) | read | Retrieves a presigned download URL for upload data from Dromo. |
| [Get Upload Metadata](actions/get-upload-metadata.md) | read | Retrieves metadata for an upload from Dromo. |
| [List Uploads](actions/list-uploads.md) | read | Retrieves all upload records from Dromo. |

