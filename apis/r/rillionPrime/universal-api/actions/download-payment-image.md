# Rillion Prime Pay: Download Payment Image



```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/download-payment-image/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Pay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/download-payment-image/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "imageUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/download-payment-image/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "imageUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageUrl` | string | yes | Use the full image URL returned by List Payment Images for check images. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentType": "string",
      "enableRangeProcessing": true,
      "entityTag": {},
      "fileContents": "string",
      "fileDownloadName": "Ava Chen",
      "lastModified": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentType` | string |  |
| `enableRangeProcessing` | boolean |  |
| `entityTag` | object |  |
| `fileContents` | string |  |
| `fileDownloadName` | string |  |
| `lastModified` | object |  |

## Native endpoint

Through the native Rillion Prime Pay API, this operation is `GET /payment/images/download` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-payment-image.md) for the provider-specific parameters and requirements.

