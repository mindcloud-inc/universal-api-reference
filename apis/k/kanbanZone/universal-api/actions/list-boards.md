# Kanban Zone: List Boards

Retrieves boards from Kanban Zone.

```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanZone/actions/list-boards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kanban Zone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanZone/actions/list-boards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanZone/actions/list-boards/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeArchived` | boolean | no | Include archived boards in the response. |
| `includeColumns` | boolean | no | Include columns for boards in the response. |
| `includeCustomFields` | boolean | no | Include custom fields for boards in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "boards": [
        {}
      ],
      "count": 1,
      "errors": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `boards` | array<object> |  |
| `count` | number |  |
| `errors` | object |  |

## Native endpoint

Through the native Kanban Zone API, this operation is `GET /boards` (base URL `https://integrations.kanbanzone.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-boards.md) for the provider-specific parameters and requirements.

