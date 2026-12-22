# PokeAPI Core: Get Move

Retrieves a move from PokeAPI Core.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-move/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-move/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-move/run', {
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
| `idOrName` | string | yes | Move numeric ID or exact PokeAPI move name. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accuracy": 1,
      "damage_class": {},
      "effect_entries": [
        {}
      ],
      "generation": {},
      "id": 1,
      "learned_by_pokemon": [
        {}
      ],
      "name": "Ava Chen",
      "power": 1,
      "pp": 1,
      "priority": 1,
      "type": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accuracy` | number | Move accuracy, when provided. |
| `damage_class` | object | Damage class reference. |
| `effect_entries` | array<object> | Localized effect text entries. |
| `generation` | object | Generation reference. |
| `id` | number | Numeric move identifier. |
| `learned_by_pokemon` | array<object> | Pokemon that can learn the move. |
| `name` | string | Move resource name. |
| `power` | number | Move power, when provided. |
| `pp` | number | Move PP value. |
| `priority` | number | Move priority value. |
| `type` | object | Move type reference. |

## Native endpoint

Through the native PokeAPI Core API, this operation is `GET /move/[:idOrName]/` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-move.md) for the provider-specific parameters and requirements.

