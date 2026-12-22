# PokeAPI Core: Get Pokemon

Retrieves a Pokemon from PokeAPI Core.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-pokemon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-pokemon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idOrName": "ditto"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-pokemon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idOrName": "ditto"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idOrName` | string | yes | Pokemon numeric ID or exact PokeAPI name, such as ditto. Example: `ditto`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abilities": [
        {}
      ],
      "base_experience": 1,
      "forms": [
        {}
      ],
      "height": 1,
      "id": 1,
      "moves": [
        {}
      ],
      "name": "Ava Chen",
      "species": {},
      "sprites": {},
      "stats": [
        {}
      ],
      "types": [
        {}
      ],
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abilities` | array<object> | Abilities associated with the Pokemon. |
| `base_experience` | number | Base experience value for the Pokemon. |
| `forms` | array<object> | Pokemon form references. |
| `height` | number | Pokemon height in decimetres. |
| `id` | number | Numeric Pokemon identifier. |
| `moves` | array<object> | Move learnset records. |
| `name` | string | Pokemon resource name. |
| `species` | object | Pokemon species reference. |
| `sprites` | object | Sprite image URL set. |
| `stats` | array<object> | Base stat values. |
| `types` | array<object> | Pokemon type slots. |
| `weight` | number | Pokemon weight in hectograms. |

## Native endpoint

Through the native PokeAPI Core API, this operation is `GET /pokemon/[:idOrName]/` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokemon.md) for the provider-specific parameters and requirements.

