# <img src="https://images.mindcloud.co/apps/icons/icon-2_1777323457445.png" alt="File (CSV, JSON, Excel, Feather, Parquet) logo" width="28" height="28"> File (CSV, JSON, Excel, Feather, Parquet): Universal API

Parse and inspect CSV, JSON, Excel, Feather, and Parquet files

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/fileCSVJSONExcelFeatherParquet/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 17
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://airbyte.com
- **Vendor API docs:** https://docs.airbyte.com/integrations/sources/file

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get File Connector Metadata](actions/get-file-connector-metadata.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileCSVJSONExcelFeatherParquet/actions/get-file-connector-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (17)

### File Connector Metadata

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Connector Metadata](actions/get-file-connector-metadata.md) | read | Retrieves metadata for the File source connector. |

### File Row Preview

| Action | Operation | Description |
| --- | --- | --- |
| [Preview File Rows](actions/preview-file-rows.md) | read | Retrieves preview rows from a file source. |

### File Schema

| Action | Operation | Description |
| --- | --- | --- |
| [Infer File Schema](actions/infer-file-schema.md) | read | Retrieves an inferred schema for a file source. |

### File Source Config

| Action | Operation | Description |
| --- | --- | --- |
| [Build Azure Blob File Config](actions/build-azure-blob-file-config.md) | create | Creates an Azure Blob file source configuration. |
| [Build GCS File Config](actions/build-gcs-file-config.md) | create | Creates a GCS file source configuration. |
| [Build HTTPS File Config](actions/build-https-file-config.md) | create | Creates an HTTPS file source configuration. |
| [Build Local File Config](actions/build-local-file-config.md) | create | Creates a local file source configuration. |
| [Build S3 File Config](actions/build-s3-file-config.md) | create | Creates an S3 file source configuration. |
| [Build SCP File Config](actions/build-scp-file-config.md) | create | Creates an SCP file source configuration. |
| [Build SFTP File Config](actions/build-sftp-file-config.md) | create | Creates an SFTP file source configuration. |
| [Build SSH File Config](actions/build-ssh-file-config.md) | create | Creates an SSH file source configuration. |
| [Check File Access / Connectivity](actions/check-file-access-connectivity.md) | read | Retrieves connectivity guidance for a file source. |
| [Validate File Source Configuration](actions/validate-file-source-configuration.md) | read | Retrieves validation requirements for a file source configuration. |

### File Source Spec

| Action | Operation | Description |
| --- | --- | --- |
| [Get File Source Spec](actions/get-file-source-spec.md) | read | Retrieves the File source specification. |

### File Stream

| Action | Operation | Description |
| --- | --- | --- |
| [List Available Streams](actions/list-available-streams.md) | read | Retrieves available streams for a file source. |

### Supported File Format

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supported File Formats](actions/get-supported-file-formats.md) | read | Retrieves supported file formats for the File source. |

### Supported Storage Provider

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supported Storage Providers](actions/get-supported-storage-providers.md) | read | Retrieves supported storage providers for the File source. |

