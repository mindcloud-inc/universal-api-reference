# PokéAPI: Get Pokeathlon Stat

Retrieves details for a pokeathlon stat from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokeathlon-stat/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokeathlon-stat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "pokeathlonStatId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-pokeathlon-stat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "pokeathlonStatId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `pokeathlonStatId` | string | yes | Identifier for the requested Pokeathlon Stat record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "affecting_natures": {},
      "id": 1,
      "name": "Ava Chen",
      "names": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `affecting_natures` | object |  |
| `id` | number |  |
| `name` | string |  |
| `names` | array<object> |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET pokeathlon-stat/:pokeathlonStatId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokeathlon-stat.md) for the provider-specific parameters and requirements.

