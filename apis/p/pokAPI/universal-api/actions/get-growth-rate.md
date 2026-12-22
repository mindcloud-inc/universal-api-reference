# PokéAPI: Get Growth Rate

Retrieves details for a growth rate from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-growth-rate/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-growth-rate/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "growthRateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-growth-rate/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "growthRateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `growthRateId` | string | yes | Identifier for the requested Growth Rate record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "descriptions": [
        {}
      ],
      "formula": "string",
      "id": 1,
      "levels": [
        {}
      ],
      "name": "Ava Chen",
      "pokemon_species": [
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
| `descriptions` | array<object> |  |
| `formula` | string |  |
| `id` | number |  |
| `levels` | array<object> |  |
| `name` | string |  |
| `pokemon_species` | array<object> |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET growth-rate/:growthRateId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-growth-rate.md) for the provider-specific parameters and requirements.

