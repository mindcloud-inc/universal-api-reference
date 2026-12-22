# Scryfall: Autocomplete Card Names

Finds card names in Scryfall by fuzzy text match.

```
POST https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/autocomplete-card-names/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scryfall `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/autocomplete-card-names/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "lightning"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/autocomplete-card-names/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "lightning"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `q` | string | yes | Partial card name for autocomplete suggestions. Example: `lightning`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        "string"
      ],
      "object": "string",
      "total_values": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<string> |  |
| `object` | string |  |
| `total_values` | number |  |

## Native endpoint

Through the native Scryfall API, this operation is `GET cards/autocomplete` (base URL `https://api.scryfall.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/autocomplete-card-names.md) for the provider-specific parameters and requirements.

