# PokeAPI Core: Get Region

Retrieves a region from PokeAPI Core.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-region/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokeAPI Core `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-region/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokeAPICore/actions/get-region/run', {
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
| `idOrName` | string | yes | Region numeric ID or exact PokeAPI region name. Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "locations": [
        {}
      ],
      "main_generation": {},
      "name": "Ava Chen",
      "names": [
        {}
      ],
      "pokedexes": [
        {}
      ],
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
| `id` | number | Numeric region identifier. |
| `locations` | array<object> | Locations in this region. |
| `main_generation` | object | Main generation reference. |
| `name` | string | Region resource name. |
| `names` | array<object> | Localized region names. |
| `pokedexes` | array<object> | Pokedexes associated with this region. |
| `version_groups` | array<object> | Version groups associated with this region. |

## Native endpoint

Through the native PokeAPI Core API, this operation is `GET /region/[:idOrName]/` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-region.md) for the provider-specific parameters and requirements.

