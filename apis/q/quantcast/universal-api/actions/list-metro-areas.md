# Quantcast: List Metro Areas

Retrieves metro areas from Quantcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/list-metro-areas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/list-metro-areas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/list-metro-areas/run', {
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
      "metroAreas": {
        "edges": {
          "id": 1
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metroAreas` | object | Metro areas connection returned by Quantcast. |
| `metroAreas.edges` | array<object> | Metro area nodes in the result set. |
| `metroAreas.edges.id` | number | Quantcast metro area identifier. |

## Native endpoint

Through the native Quantcast API, this operation is `GET /api/v2/graphql` (base URL `https://developers.quantcast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-metro-areas.md) for the provider-specific parameters and requirements.

