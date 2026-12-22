# <img src="https://images.mindcloud.co/apps/icons/convert-hub_1775760142993.png" alt="ConvertHub logo" width="28" height="28"> ConvertHub: Universal API

Convert files, check formats, and track conversion jobs

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/convertHub/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 16
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://converthub.com
- **Vendor API docs:** https://converthub.com/api/docs

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Account Details](actions/get-account-details.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/convertHub/actions/get-account-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (16)

### Account

| Action | Operation | Description |
| --- | --- | --- |
| [Get Account Details](actions/get-account-details.md) | read | Retrieves account credits and plan details from ConvertHub. |

### Conversion Job

| Action | Operation | Description |
| --- | --- | --- |
| [Cancel Job](actions/cancel-job.md) | delete | Cancels an active conversion job in ConvertHub. |
| [Convert File from Base64](actions/convert-file-from-base64.md) | create | Creates a file conversion job from base64 content in ConvertHub. |
| [Convert File from URL](actions/convert-file-from-url.md) | create | Creates a file conversion job from a URL in ConvertHub. |
| [Delete Conversion File](actions/delete-conversion-file.md) | delete | Deletes a completed conversion file from ConvertHub. |
| [Get Job Status](actions/get-job-status.md) | read | Retrieves a conversion job's status from ConvertHub. |
| [Submit File for Conversion](actions/submit-file-for-conversion.md) | create | Creates a file conversion job in ConvertHub. |

### Conversion Result

| Action | Operation | Description |
| --- | --- | --- |
| [Get Download URL](actions/get-download-url.md) | read | Retrieves a converted file URL or base64 content from ConvertHub. |

### Conversion Support

| Action | Operation | Description |
| --- | --- | --- |
| [Check Conversion Support](actions/check-conversion-support.md) | read | Checks whether ConvertHub supports a specific format conversion. |

### Format Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Supported Formats](actions/get-supported-formats.md) | read | Retrieves supported file formats from ConvertHub. |

### Format Conversion Catalog

| Action | Operation | Description |
| --- | --- | --- |
| [Get Format Conversions](actions/get-format-conversions.md) | read | Retrieves supported target formats for a source format in ConvertHub. |

### Format Conversion Map

| Action | Operation | Description |
| --- | --- | --- |
| [Get All Supported Conversions](actions/get-all-supported-conversions.md) | read | Retrieves all supported conversion mappings from ConvertHub. |

### Health

| Action | Operation | Description |
| --- | --- | --- |
| [Health Check](actions/health-check.md) | read | Retrieves API health and statistics from ConvertHub. |

### Upload Session

| Action | Operation | Description |
| --- | --- | --- |
| [Complete Chunked Upload](actions/complete-chunked-upload.md) | update | Completes a chunked upload and starts conversion in ConvertHub. |
| [Initialize Chunked Upload](actions/initialize-chunked-upload.md) | create | Creates a chunked upload session in ConvertHub. |
| [Upload Chunk](actions/upload-chunk.md) | update | Uploads one file chunk to ConvertHub. |

