# SearchApi: Search Videos



```
POST https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SearchApi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "scraping guides"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/searchApi/actions/search-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "scraping guides"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Example: `scraping guides`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "relatedSearches": [
        {}
      ],
      "searchInformation": {},
      "searchMetadata": {},
      "searchParameters": {},
      "videos": [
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
| `relatedSearches` | array<object> |  |
| `searchInformation` | object |  |
| `searchMetadata` | object |  |
| `searchParameters` | object |  |
| `videos` | array<object> |  |

## Native endpoint

Through the native SearchApi API, this operation is `GET /search` (base URL `https://www.searchapi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-videos.md) for the provider-specific parameters and requirements.

