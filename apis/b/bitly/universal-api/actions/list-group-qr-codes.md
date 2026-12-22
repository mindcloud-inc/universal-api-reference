# Bitly: List Group QR Codes

Retrieves QR codes for a group in Bitly.

```
POST https://connect.mindcloud.co/v2/universal/apps/bitly/actions/list-group-qr-codes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bitly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bitly/actions/list-group-qr-codes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupGuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bitly/actions/list-group-qr-codes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupGuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupGuid` | string | yes |  |
| `size` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "next": "string",
        "searchAfter": "string",
        "size": 1
      },
      "qrCodes": [
        {
          "archived": true,
          "created": "string",
          "groupGuid": "string",
          "longUrls": [
            "https://example.com"
          ],
          "qrcodeId": "string",
          "qrCodeType": "string",
          "title": "string",
          "updated": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination.next` | string |  |
| `pagination.searchAfter` | string |  |
| `pagination.size` | number |  |
| `qrCodes[].archived` | boolean |  |
| `qrCodes[].created` | string |  |
| `qrCodes[].groupGuid` | string |  |
| `qrCodes[].longUrls[]` | string |  |
| `qrCodes[].qrcodeId` | string |  |
| `qrCodes[].qrCodeType` | string |  |
| `qrCodes[].title` | string |  |
| `qrCodes[].updated` | string |  |

## Native endpoint

Through the native Bitly API, this operation is `GET /groups/:group_guid/qr-codes` (base URL `https://api-ssl.bitly.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-group-qr-codes.md) for the provider-specific parameters and requirements.

