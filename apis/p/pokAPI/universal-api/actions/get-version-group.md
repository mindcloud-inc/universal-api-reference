# PokéAPI: Get Version Group

Retrieves details for a version group from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-version-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-version-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "versionGroupId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-version-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "versionGroupId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `versionGroupId` | string | yes | Identifier for the requested Version Group record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "generation": {},
      "id": 1,
      "move_learn_methods": [
        {}
      ],
      "name": "Ava Chen",
      "order": 1,
      "pokedexes": [
        {}
      ],
      "regions": [
        {}
      ],
      "versions": [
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
| `generation` | object |  |
| `id` | number |  |
| `move_learn_methods` | array<object> |  |
| `name` | string |  |
| `order` | number |  |
| `pokedexes` | array<object> |  |
| `regions` | array<object> |  |
| `versions` | array<object> |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET version-group/:versionGroupId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-version-group.md) for the provider-specific parameters and requirements.

