# BodyGraph: Search Locations

Finds locations in BodyGraph by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/search-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BodyGraph `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/search-locations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bodyGraph/actions/search-locations/run', {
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
| `query` | string | yes | A search word to find locations. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "admin1": "string",
      "asciiname": "Ava Chen",
      "country": "string",
      "geo": "string",
      "timezone": "string",
      "tokens": [
        "string"
      ],
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `admin1` | string |  |
| `asciiname` | string |  |
| `country` | string |  |
| `geo` | string |  |
| `timezone` | string |  |
| `tokens` | array<string> |  |
| `value` | string |  |

## Native endpoint

Through the native BodyGraph API, this operation is `GET /v210502/locations` (base URL `https://api.bodygraphchart.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-locations.md) for the provider-specific parameters and requirements.

