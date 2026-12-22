# Monday: Get Item Details with Connect Board Item ID's

Retrieves item details and linked board items from Monday.

```
POST https://connect.mindcloud.co/v2/universal/apps/monday/actions/get-item-details-with-connect-board-item-i-ds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monday/actions/get-item-details-with-connect-board-item-i-ds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": 1,
    "linkedBoardId": "https://example.com",
    "connectColumnId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monday/actions/get-item-details-with-connect-board-item-i-ds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": 1,
      "linkedBoardId": "https://example.com",
      "connectColumnId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | number | yes | Accepts multiple values as an array. |
| `includeMirrors` | boolean | no | If the column is a mirror, get the value from the destination board Default: `False`. |
| `linkedBoardId` | string | yes |  |
| `connectColumnId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creator": {
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen",
        "title": "string"
      },
      "email": "ava@example.com",
      "group": {
        "archived": true,
        "color": "string",
        "deleted": true,
        "id": "string",
        "title": "string"
      },
      "id": "string",
      "name": "Ava Chen",
      "state": "string",
      "updates": [
        {
          "body": "string",
          "id": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creator.email` | string |  |
| `creator.id` | string |  |
| `creator.name` | string |  |
| `creator.title` | string |  |
| `email` | string |  |
| `group.archived` | boolean |  |
| `group.color` | string |  |
| `group.deleted` | boolean |  |
| `group.id` | string |  |
| `group.title` | string |  |
| `id` | string |  |
| `name` | string |  |
| `state` | string |  |
| `updates[].body` | string |  |
| `updates[].id` | string |  |

## Native endpoint

Through the native Monday API, this operation is `POST` (base URL `https://api.monday.com/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item-details-with-connect-board-item-i-ds.md) for the provider-specific parameters and requirements.

