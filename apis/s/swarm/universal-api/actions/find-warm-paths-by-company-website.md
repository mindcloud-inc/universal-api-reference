# Swarm: Find Warm Paths by Company Website

Finds warm paths in Swarm by company website.

```
POST https://connect.mindcloud.co/v2/universal/apps/swarm/actions/find-warm-paths-by-company-website/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Swarm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/swarm/actions/find-warm-paths-by-company-website/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/swarm/actions/find-warm-paths-by-company-website/run', {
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
      "count": 1,
      "items": [
        {}
      ],
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `items` | array<object> |  |
| `total_count` | number |  |

## Native endpoint

Through the native Swarm API, this operation is `POST /v2/profiles/network-mapper` (base URL `https://bee.theswarm.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-warm-paths-by-company-website.md) for the provider-specific parameters and requirements.

