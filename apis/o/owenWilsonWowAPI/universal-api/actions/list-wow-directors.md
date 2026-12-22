# Owen Wilson Wow API: List Wow Directors



```
POST https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/list-wow-directors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Owen Wilson Wow API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/list-wow-directors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/list-wow-directors/run', {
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
    {}
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[]` | array<string> | Directors of movies containing a wow. |

## Native endpoint

Through the native Owen Wilson Wow API API, this operation is `GET /wows/directors` (base URL `https://owen-wilson-wow-api.onrender.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-wow-directors.md) for the provider-specific parameters and requirements.

