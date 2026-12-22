# WaiverForever: Get Tracking Waiver

Retrieves a waiver from WaiverForever by tracking ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-tracking-waiver/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverForever `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-tracking-waiver/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/get-tracking-waiver/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingId` | string | yes | Tracking identifier returned by Request Waiver. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {}
      ],
      "device": {},
      "geolocation": {},
      "hasPdf": true,
      "id": "string",
      "ip": "string",
      "note": "string",
      "pictures": [
        {}
      ],
      "receivedAt": 1,
      "requestId": "string",
      "s3PdfDownloadUrl": "https://example.com",
      "signedAt": 1,
      "status": "string",
      "tags": [
        "string"
      ],
      "templateId": "string",
      "templateTitle": "string",
      "templateVersion": "string",
      "trackingId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Filled waiver fields. |
| `device` | object | Signing device details. |
| `geolocation` | object | Signing geolocation. |
| `hasPdf` | boolean | Whether a PDF is available. |
| `id` | string | Signed waiver identifier. |
| `ip` | string | Signer IP address. |
| `note` | string | Waiver note. |
| `pictures` | array<object> | Pictures attached to the waiver. |
| `receivedAt` | number | Server received timestamp. |
| `requestId` | string | Waiver request identifier if present. |
| `s3PdfDownloadUrl` | string | Temporary PDF download URL when available. |
| `signedAt` | number | Waiver signed timestamp. |
| `status` | string | Waiver status. |
| `tags` | array<string> | Waiver tags. |
| `templateId` | string | Template identifier. |
| `templateTitle` | string | Template title. |
| `templateVersion` | string | Template version. |
| `trackingId` | string | Tracking identifier if present. |

## Native endpoint

Through the native WaiverForever API, this operation is `GET /openapi/v1/waiver/tracking/:tracking_id` (base URL `https://api.waiverforever.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracking-waiver.md) for the provider-specific parameters and requirements.

