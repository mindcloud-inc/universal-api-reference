# LoopedIn: List Feedback for Board

Retrieves feedback for a feedback board in LoopedIn.

```
POST https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/list-feedback-for-board/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoopedIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/list-feedback-for-board/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopedIn/actions/list-feedback-for-board/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The LoopedIn feedback board ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": "string",
      "feedback": [
        {}
      ],
      "id": "string",
      "public": true,
      "title": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | string |  |
| `feedback` | array<object> |  |
| `id` | string |  |
| `public` | boolean |  |
| `title` | string |  |
| `workspace` | string |  |

## Native endpoint

Through the native LoopedIn API, this operation is `GET /feedback-boards/:id/feedback` (base URL `https://api.loopedin.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-feedback-for-board.md) for the provider-specific parameters and requirements.

