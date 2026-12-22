# Scryfall: Get Bulk Data

Retrieves a bulk data record from Scryfall by type.

```
POST https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/get-bulk-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scryfall `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/get-bulk-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "oracle_cards"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/get-bulk-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "oracle_cards"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | Bulk data type, such as oracle_cards, unique_artwork, default_cards, all_cards, or rulings. Example: `oracle_cards`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "download_uri": "string",
      "id": "string",
      "name": "Ava Chen",
      "size": 1,
      "type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `download_uri` | string |  |
| `id` | string |  |
| `name` | string |  |
| `size` | number |  |
| `type` | string |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Scryfall API, this operation is `GET bulk-data/:type` (base URL `https://api.scryfall.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bulk-data.md) for the provider-specific parameters and requirements.

