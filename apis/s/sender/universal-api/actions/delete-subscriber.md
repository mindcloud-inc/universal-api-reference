# Sender: Delete Subscriber



```
POST https://connect.mindcloud.co/v2/universal/apps/sender/actions/delete-subscriber/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sender/actions/delete-subscriber/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscribers[]": "user@example.com,another@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sender/actions/delete-subscriber/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscribers[]": "user@example.com,another@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscribers[]` | array<string> | yes | Array of subscriber emails to be deleted. Example: `user@example.com,another@example.com`. |
| `conditions` | string | no | Select subscribers in bulk. Cannot be combined with subscribers. Example: `status=UNSUBSCRIBED`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleteInstance": "string",
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleteInstance` | string |  |
| `message` | string |  |

## Native endpoint

Through the native Sender API, this operation is `DELETE /subscribers` (base URL `https://api.sender.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-subscriber.md) for the provider-specific parameters and requirements.

