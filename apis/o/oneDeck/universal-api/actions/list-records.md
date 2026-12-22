# OneDeck: List Records

Retrieves records from a specific OneDeck board.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneDeck/actions/list-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneDeck `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneDeck/actions/list-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "boardId": "1ff5d564-2ea6-4053-8c20-fac2ef32f059"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneDeck/actions/list-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "boardId": "1ff5d564-2ea6-4053-8c20-fac2ef32f059"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `boardId` | string | yes | The OneDeck board ID. Example: `1ff5d564-2ea6-4053-8c20-fac2ef32f059`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filtersJson` | string | no | Optional JSON array for the docs filters parameter. Example: `[object Object]`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OneDeck API returns.

## Native endpoint

Through the native OneDeck API, this operation is `GET /boards/{{boardId}}/records` (base URL `https://{{credentials.accountName}}.onedeck.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-records.md) for the provider-specific parameters and requirements.

