# Papyrs: Search Results



```
POST https://connect.mindcloud.co/v2/universal/apps/papyrs/actions/search-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Papyrs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papyrs/actions/search-results/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/papyrs/actions/search-results/run', {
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
| `q` | string | yes | The Papyrs search query. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {
          "cat": "string",
          "desc": "string",
          "icon": "string",
          "id": "string",
          "lnk": "string",
          "weight": 1
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results` | array<object> | Search results. |
| `results[].cat` | string | Result category. |
| `results[].desc` | string | Search result description. |
| `results[].icon` | string | Papyrs icon class for the result. |
| `results[].id` | string | Papyrs object ID. |
| `results[].lnk` | string | Relative result link. |
| `results[].weight` | number | Search relevance score. |

## Native endpoint

Through the native Papyrs API, this operation is `GET /search/query/` (base URL `https://{{credentials.subdomain}}.papyrs.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-results.md) for the provider-specific parameters and requirements.

