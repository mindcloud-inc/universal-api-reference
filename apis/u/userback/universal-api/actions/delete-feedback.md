# Userback: Delete Feedback

Deletes a Userback feedback item.

```
POST https://connect.mindcloud.co/v2/universal/apps/userback/actions/delete-feedback/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Userback `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/userback/actions/delete-feedback/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedbackId": "7378423"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/userback/actions/delete-feedback/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedbackId": "7378423"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `feedbackId` | number | yes | Feedback ID to delete. Example: `7378423`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response` | boolean |  |

## Native endpoint

Through the native Userback API, this operation is `DELETE /feedback/:id` (base URL `https://rest.userback.io/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-feedback.md) for the provider-specific parameters and requirements.

