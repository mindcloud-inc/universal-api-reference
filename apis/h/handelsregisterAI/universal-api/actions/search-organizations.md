# Handelsregister AI: Search Organizations

Finds organizations in Handelsregister AI by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/search-organizations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Handelsregister AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/search-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "BMW AG"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/handelsregisterAI/actions/search-organizations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "BMW AG"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Company name, registration number, or search query. Example: `BMW AG`. |
| `limit` | number | no | Maximum number of results to return (default: 10, max: 100). Default: `10`. Example: `10`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `skip` | number | no | Number of results to skip (default: 0). Default: `0`. Example: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meta": {},
      "results": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meta` | object | Request metadata. |
| `results` | array<object> | Matching organizations. |
| `total` | number | Total number of matches. |

## Native endpoint

Through the native Handelsregister AI API, this operation is `GET /search-organizations` (base URL `https://handelsregister.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-organizations.md) for the provider-specific parameters and requirements.

