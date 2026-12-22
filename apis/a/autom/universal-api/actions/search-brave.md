# Autom: Search Brave

Finds Brave search results in Autom.

```
POST https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-brave/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Autom `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-brave/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "MindCloud"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/autom/actions/search-brave/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "MindCloud"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | The Brave query to run. Example: `MindCloud`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Result page number to request. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "organicResults": [
        {
          "displayedLink": "https://example.com",
          "domain": "string",
          "link": "https://example.com",
          "position": 1,
          "snippet": "string",
          "snippetMatched": [
            "string"
          ],
          "title": "string"
        }
      ],
      "searchParameters": {
        "engine": "string",
        "page": 1,
        "q": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `organicResults[].displayedLink` | string |  |
| `organicResults[].domain` | string |  |
| `organicResults[].link` | string |  |
| `organicResults[].position` | number |  |
| `organicResults[].snippet` | string |  |
| `organicResults[].snippetMatched[]` | string |  |
| `organicResults[].title` | string |  |
| `searchParameters.engine` | string |  |
| `searchParameters.page` | number |  |
| `searchParameters.q` | string |  |

## Native endpoint

Through the native Autom API, this operation is `GET /v1/brave/search` (base URL `https://api.autom.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-brave.md) for the provider-specific parameters and requirements.

