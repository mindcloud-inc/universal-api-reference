# Tailwind: List Board Lists

Retrieves board lists from Tailwind.

```
POST https://connect.mindcloud.co/v2/universal/apps/tailwind/actions/list-board-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tailwind `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tailwind/actions/list-board-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tailwind/actions/list-board-lists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | Pinterest account ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "boards": [
        {}
      ],
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string | Pinterest account ID. |
| `boards` | array<object> | Boards included in this board list. |
| `id` | number | Board list ID. |
| `name` | string | Board list name. |

## Native endpoint

Through the native Tailwind API, this operation is `GET /v1/accounts/:accountId/board-lists` (base URL `https://api-v1.tailwind.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-board-lists.md) for the provider-specific parameters and requirements.

