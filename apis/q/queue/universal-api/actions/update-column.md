# Queue: Update Column

Updates an existing column in Queue.

```
POST https://connect.mindcloud.co/v2/universal/apps/queue/actions/update-column/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Queue `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/queue/actions/update-column/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "columnId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/queue/actions/update-column/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "columnId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `columnId` | string | yes | Required path parameter from columns/:column_id. |
| `title` | string | no | The title of the column |
| `position` | number | no | The column's position (0-indexed) within the project |
| `stage` | string | no | The internal stage type of the column. Can be 'in_queue', 'in_progress', or 'done' |
| `finished` | boolean | no | Whether tasks in this column are marked as finished |
| `startTimer` | boolean | no | Whether tasks in this column should start the timer automatically |

## Response

```json
{
  "success": true,
  "data": [
    {
      "finished": true,
      "id": "string",
      "position": 1,
      "stage": "string",
      "startTimer": true,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `finished` | boolean |  |
| `id` | string |  |
| `position` | number |  |
| `stage` | string |  |
| `startTimer` | boolean |  |
| `title` | string |  |

## Native endpoint

Through the native Queue API, this operation is `PATCH columns/:column_id` (base URL `https://app.usequeue.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-column.md) for the provider-specific parameters and requirements.

