# PokéAPI: Get Super Contest Effect

Retrieves details for a super contest effect from PokéAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-super-contest-effect/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PokéAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-super-contest-effect/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "superContestEffectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pokAPI/actions/get-super-contest-effect/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "superContestEffectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `superContestEffectId` | string | yes | Identifier for the requested Super Contest Effect record. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appeal": 1,
      "flavor_text_entries": [
        {}
      ],
      "id": 1,
      "moves": [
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
| `appeal` | number |  |
| `flavor_text_entries` | array<object> |  |
| `id` | number |  |
| `moves` | array<object> |  |

## Native endpoint

Through the native PokéAPI API, this operation is `GET super-contest-effect/:superContestEffectId` (base URL `https://pokeapi.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-super-contest-effect.md) for the provider-specific parameters and requirements.

