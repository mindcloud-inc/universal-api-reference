# HasData: Search Google SERP

Retrieves Google SERP results from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-serp/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-serp/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-google-serp/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `location` | string | no | Google canonical location for the search. |
| `num` | string | no | Number of results to return per page. |
| `q` | string | yes | Search term to send to Google. |
| `start` | string | no | Number of results to skip for pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "knowledgeGraph": {},
      "organicResults": [
        {}
      ],
      "pagination": {},
      "relatedSearches": [
        {}
      ],
      "requestMetadata": {},
      "searchInformation": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `knowledgeGraph` | object |  |
| `organicResults` | array<object> |  |
| `pagination` | object |  |
| `relatedSearches` | array<object> |  |
| `requestMetadata` | object |  |
| `searchInformation` | object |  |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/google/serp` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-google-serp.md) for the provider-specific parameters and requirements.

