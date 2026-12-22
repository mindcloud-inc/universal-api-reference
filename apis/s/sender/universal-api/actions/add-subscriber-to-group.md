# Sender: Add Subscriber to Group



```
POST https://connect.mindcloud.co/v2/universal/apps/sender/actions/add-subscriber-to-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sender/actions/add-subscriber-to-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupId": "grp_123",
    "subscribers[]": "user@example.com,another@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sender/actions/add-subscriber-to-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupId": "grp_123",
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
| `groupId` | string | yes | Provide the group id. Example: `grp_123`. |
| `subscribers[]` | array<string> | yes | Array of email addresses that would be added to this group. Example: `user@example.com,another@example.com`. |
| `conditions` | string | no | Select subscribers in bulk. Cannot be combined with subscribers. Example: `status=ACTIVE`. |
| `triggerAutomation` | boolean | no | Send false to avoid activating an automation. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": {
        "nonExistingSubscribers": [
          "string"
        ],
        "subscribersAddedToGroup": [
          "string"
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | object |  |
| `message.nonExistingSubscribers` | array<string> |  |
| `message.subscribersAddedToGroup` | array<string> |  |

## Native endpoint

Through the native Sender API, this operation is `POST /subscribers/groups/:groupId` (base URL `https://api.sender.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-subscriber-to-group.md) for the provider-specific parameters and requirements.

