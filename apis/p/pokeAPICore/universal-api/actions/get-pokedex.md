# PokeAPI Core: Get Pokedex

Retrieves a Pokedex from PokeAPI Core.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-pokedex/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-pokedex/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idOrName": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-pokedex/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idOrName": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idOrName` | string | yes | Pokedex numeric ID or exact PokeAPI pokedex name. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "descriptions": [
        {}
      ],
      "id": 1,
      "is_main_series": true,
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "pokemon_entries": [
        {}
      ],
      "region": {},
      "version_groups": [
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
| `descriptions` | array<object> | Localized pokedex descriptions. |
| `id` | number | Numeric pokedex identifier. |
| `is_main_series` | boolean | Whether this pokedex belongs to the main series. |
| `name` | string | Pokedex resource name. |
| `names` | array<object> | Localized pokedex names. |
| `pokemon_entries` | array<object> | Pokemon entries in this pokedex. |
| `region` | object | Region reference, when available. |
| `version_groups` | array<object> | Version groups associated with this pokedex. |

## Native endpoint

Through the native PokeAPI Core API, this operation is `GET /pokedex/[:idOrName]/` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pokedex.md) for the provider-specific parameters and requirements.

