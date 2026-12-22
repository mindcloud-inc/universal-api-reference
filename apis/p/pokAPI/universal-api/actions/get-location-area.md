# PokéAPI: Get Location Area

Retrieves details for a location area from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-location-area/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-location-area/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "locationAreaId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-location-area/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "locationAreaId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `locationAreaId` | string | yes | Identifier for the requested Location Area record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "encounter_method_rates": [
        {}
      ],
      "game_index": 1,
      "id": 1,
      "location": {},
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "pokemon_encounters": [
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
| `encounter_method_rates` | array<object> |  |
| `game_index` | number |  |
| `id` | number |  |
| `location` | object |  |
| `name` | string |  |
| `names` | array<object> |  |
| `pokemon_encounters` | array<object> |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET location-area/:locationAreaId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-location-area.md) for the provider-specific parameters and requirements.

