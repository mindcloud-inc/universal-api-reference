# SmartrMail: Remove Subscriber From List

Removes a subscriber from a specific SmartrMail list.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartrMail/actions/remove-subscriber-from-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartrMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartrMail/actions/remove-subscriber-from-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string",
    "subscriberIdentifier": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartrMail/actions/remove-subscriber-from-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string",
      "subscriberIdentifier": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | The ID of the requested list. |
| `subscriberIdentifier` | string | yes | The email address, phone number, or UID of the requested subscriber. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SmartrMail API returns.

## Native endpoint

Through the native SmartrMail API, this operation is `DELETE /lists/:list_id/list_subscribers/:email_or_phone_or_uid` (base URL `https://go.smartrmail.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-subscriber-from-list.md) for the provider-specific parameters and requirements.

