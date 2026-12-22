# GSA Site Scanning: Universal API

Use SITA Flex Scan API to read travel documents, barcodes, and frequent flyer cards from supported scan devices.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/gSASiteScanning/latest
- **Category:** Business Intelligence / Data Extraction
- **Actions:** 3
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.developer.aero/api-catalog/flex/scan-api/overview
- **Vendor API docs:** https://www.developer.aero/api-catalog/flex/scan-api-v2

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Get Scan Device](actions/get-scan-device.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSASiteScanning/actions/get-scan-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "scanner-123"
  }
}'
```

## Actions (3)

### Device

| Action | Operation | Description |
| --- | --- | --- |
| [Get Scan Device](actions/get-scan-device.md) | read | Retrieves a scan device by device ID. |
| [Start Scanning](actions/start-scanning.md) | update | Requests a scan device to start sending scan data. |
| [Stop Scanning](actions/stop-scanning.md) | update | Requests a scan device to stop sending scan data. |

