# Innform: Create Assignment

Assigns a training item to a user in Innform.

```
POST https://connect.mindcloud.co/v2/universal/apps/innform/actions/create-assignment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Innform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/innform/actions/create-assignment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/innform/actions/create-assignment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": "string",
      "userId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dueDate` | date | no | Optional assignment due date. |
| `itemId` | string | yes | Course or learning path UUID to assign. |
| `itemType` | string | no | Optional item type such as LearningPath. One of: `0`. |
| `userId` | string | yes | User UUID to assign. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Innform API returns.

## Native endpoint

Through the native Innform API, this operation is `POST /assignments` (base URL `https://api.innform.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-assignment.md) for the provider-specific parameters and requirements.

