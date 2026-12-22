# PokeAPI Core: Get Item

Retrieves an item from PokeAPI Core.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-item/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-item/run', {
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
| `idOrName` | string | yes | Item numeric ID or exact PokeAPI item name. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": [
        {}
      ],
      "category": {},
      "cost": 1,
      "effect_entries": [
        {}
      ],
      "fling_effect": {},
      "fling_power": 1,
      "id": 1,
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "sprites": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | array<object> | Item attribute references. |
| `category` | object | Item category reference. |
| `cost` | number | Item cost value. |
| `effect_entries` | array<object> | Localized effect entries. |
| `fling_effect` | object | Fling effect reference, when available. |
| `fling_power` | number | Fling power, when available. |
| `id` | number | Numeric item identifier. |
| `name` | string | Item resource name. |
| `names` | array<object> | Localized item names. |
| `sprites` | object | Item sprite URLs. |

## Native endpoint

Through the native PokeAPI Core API, this operation is `GET /item/[:idOrName]/` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item.md) for the provider-specific parameters and requirements.

