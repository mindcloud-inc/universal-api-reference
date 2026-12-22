# PageVitals: Get Page Network Chart



```
POST https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page-network-chart/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PageVitals `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page-network-chart/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "websiteId": "string",
    "pageId": "string",
    "device": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pageVitals/actions/get-page-network-chart/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "websiteId": "string",
      "pageId": "string",
      "device": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `websiteId` | string | yes |  |
| `pageId` | string | yes |  |
| `device` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bytesCss": 1,
      "bytesDoc": 1,
      "bytesFont": 1,
      "bytesImage": 1,
      "bytesJs": 1,
      "bytesMedia": 1,
      "bytesOther": 1,
      "bytesThirdparty": 1,
      "bytesTotal": 1,
      "date": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bytesCss` | number |  |
| `bytesDoc` | number |  |
| `bytesFont` | number |  |
| `bytesImage` | number |  |
| `bytesJs` | number |  |
| `bytesMedia` | number |  |
| `bytesOther` | number |  |
| `bytesThirdparty` | number |  |
| `bytesTotal` | number |  |
| `date` | string |  |

## Native endpoint

Through the native PageVitals API, this operation is `GET /:websiteId/pages/:pageId/network` (base URL `https://api.pagevitals.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-page-network-chart.md) for the provider-specific parameters and requirements.

