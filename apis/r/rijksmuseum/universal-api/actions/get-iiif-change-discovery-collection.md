# Rijksmuseum: Get IIIF Change Discovery Collection



```
POST https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-iiif-change-discovery-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rijksmuseum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-iiif-change-discovery-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rijksmuseum/actions/get-iiif-change-discovery-collection/run', {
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
      "@type": "string",
      "id": "string",
      "last": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@context` | string |  |
| `@type` | string |  |
| `id` | string |  |
| `last` | object |  |

## Native endpoint

Through the native Rijksmuseum API, this operation is `GET /cd/collection.json` (base URL `https://data.rijksmuseum.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-iiif-change-discovery-collection.md) for the provider-specific parameters and requirements.

