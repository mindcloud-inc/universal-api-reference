# IceCubes: Search Meeting Content



```
POST https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/search-meeting-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IceCubes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/search-meeting-content/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/search-meeting-content/run', {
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
| `query` | string | yes | Search query across meeting content. |
| `contentType` | string | no | Filter by content type. |
| `speaker` | string | no | Filter by speaker name. |
| `tag` | string | no | Filter by tag name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination` | object | Pagination metadata for the search results. |
| `results` | array<object> | Search results across meeting content. |

## Native endpoint

Through the native IceCubes API, this operation is `GET /search` (base URL `https://icecubes.app/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-meeting-content.md) for the provider-specific parameters and requirements.

