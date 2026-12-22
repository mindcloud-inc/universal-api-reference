# MOONTO Shopping Lists - Checkpad: List Checkpads

Retrieves a list of checkpads from Checkpad.

```
POST https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/list-checkpads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MOONTO Shopping Lists - Checkpad `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/list-checkpads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mOONTOShoppingListsCheckpad/actions/list-checkpads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "cursor": "string",
      "data": [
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
| `cursor` | string |  |
| `data` | array<object> |  |

## Native endpoint

Through the native MOONTO Shopping Lists - Checkpad API, this operation is `GET /checkpads/` (base URL `https://api.moonto.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-checkpads.md) for the provider-specific parameters and requirements.

