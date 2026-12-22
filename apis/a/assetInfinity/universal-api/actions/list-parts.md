# Asset Infinity: List Parts

Retrieves parts from Asset Infinity.

```
POST https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-parts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Asset Infinity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-parts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-parts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "description": "string",
          "hsnCode": "string",
          "partCode": "string",
          "partId": 1,
          "partName": "Ava Chen",
          "partUnit": "string",
          "receivable": true,
          "rowIndexNumber": 1
        }
      ],
      "isSuccess": true,
      "message": "string",
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].description` | string |  |
| `data[].hsnCode` | string |  |
| `data[].partCode` | string |  |
| `data[].partId` | number |  |
| `data[].partName` | string |  |
| `data[].partUnit` | string |  |
| `data[].receivable` | boolean |  |
| `data[].rowIndexNumber` | number |  |
| `isSuccess` | boolean |  |
| `message` | string |  |
| `statusCode` | number |  |

## Native endpoint

Through the native Asset Infinity API, this operation is `POST PartsList` (base URL `https://api.assetinfinity.io/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-parts.md) for the provider-specific parameters and requirements.

