# Rijksmuseum: Get Latest IIIF Change Discovery Page



```
POST https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-latest-iiif-change-discovery-page/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rijksmuseum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-latest-iiif-change-discovery-page/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-latest-iiif-change-discovery-page/run', {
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
      "@context": "string",
      "id": "string",
      "orderedItems": [
        {}
      ],
      "partOf": {},
      "prev": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `id` | string |  |
| `orderedItems` | array<object> |  |
| `partOf` | object |  |
| `prev` | object |  |
| `type` | string |  |

## Native endpoint

Through the native Rijksmuseum API, this operation is `GET /cd/pages/last.json` (base URL `https://data.rijksmuseum.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-latest-iiif-change-discovery-page.md) for the provider-specific parameters and requirements.

