# Scryfall: Get Card By Arena ID

Retrieves a card from Scryfall by Arena ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/get-card-by-arena-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scryfall `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/get-card-by-arena-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "67330"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/get-card-by-arena-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "67330"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Magic Arena card ID. Example: `67330`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "arena_id": 1,
      "collector_number": "string",
      "id": "string",
      "mtgo_id": 1,
      "multiverse_ids": [
        1
      ],
      "name": "Ava Chen",
      "object": "string",
      "oracle_text": "string",
      "scryfall_uri": "string",
      "set": "string",
      "set_name": "Ava Chen",
      "type_line": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `arena_id` | number |  |
| `collector_number` | string |  |
| `id` | string |  |
| `mtgo_id` | number |  |
| `multiverse_ids` | array<number> |  |
| `name` | string |  |
| `object` | string |  |
| `oracle_text` | string |  |
| `scryfall_uri` | string |  |
| `set` | string |  |
| `set_name` | string |  |
| `type_line` | string |  |

## Native endpoint

Through the native Scryfall API, this operation is `GET cards/arena/:id` (base URL `https://api.scryfall.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-card-by-arena-id.md) for the provider-specific parameters and requirements.

