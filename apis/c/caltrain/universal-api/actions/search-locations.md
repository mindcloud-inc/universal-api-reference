# Caltrain: Search Locations

Finds Caltrain locations by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/search-locations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caltrain `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/search-locations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Millbrae"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caltrain/actions/search-locations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Millbrae"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Location text to search for. Example: `Millbrae`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "latitude": "string",
      "longitude": "string",
      "nid": "string",
      "text": "string",
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `latitude` | string |  |
| `longitude` | string |  |
| `nid` | string |  |
| `text` | string |  |
| `weight` | number |  |

## Native endpoint

Through the native Caltrain API, this operation is `GET /search/location_autocomplete` (base URL `https://www.caltrain.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-locations.md) for the provider-specific parameters and requirements.

