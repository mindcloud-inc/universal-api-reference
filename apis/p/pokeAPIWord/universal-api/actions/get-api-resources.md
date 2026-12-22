# PokeAPI Word: Get API Resources

Retrieves available API resources from PokeAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-api-resources/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Word `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-api-resources/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPIWord/actions/get-api-resources/run', {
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
      "ability": "string",
      "berry": "string",
      "item": "string",
      "move": "string",
      "pokemon": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ability` | string |  |
| `berry` | string |  |
| `item` | string |  |
| `move` | string |  |
| `pokemon` | string |  |
| `type` | string |  |

## Native endpoint

Through the native PokeAPI Word API, this operation is `GET /` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-api-resources.md) for the provider-specific parameters and requirements.

