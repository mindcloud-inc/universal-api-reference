# Reka Vision: Search Images (V1)

Finds images in Reka Vision by text query.

```
POST https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/search-images-v1/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reka Vision `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/search-images-v1/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rekaVision/actions/search-images-v1/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes |  |
| `maxResults` | number | no |  |
| `searchMode` | list<string> | no | One of: `joined`, `vision`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `imageWeight` | number | no |  |
| `textWeight` | number | no |  |
| `threshold` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "imageId": "string",
      "imageMetadata": {},
      "imageUrl": "https://example.com",
      "score": 1,
      "uploadTimestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `imageId` | string |  |
| `imageMetadata` | object |  |
| `imageUrl` | string |  |
| `score` | number |  |
| `uploadTimestamp` | number |  |

## Native endpoint

Through the native Reka Vision API, this operation is `POST /v1/images/search` (base URL `https://vision-agent.api.reka.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-images-v1.md) for the provider-specific parameters and requirements.

