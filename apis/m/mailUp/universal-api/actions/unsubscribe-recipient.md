# MailUp: Unsubscribe Recipient

Unsubscribes a recipient from a MailUp list.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/unsubscribe-recipient/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/unsubscribe-recipient/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idList": 1,
    "idRecipient": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/unsubscribe-recipient/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idList": 1,
      "idRecipient": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idList` | number | yes |  |
| `idRecipient` | number | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MailUp API returns.

## Native endpoint

Through the native MailUp API, this operation is `DELETE Console/List/:id_List/Unsubscribe/:id_Recipient` (base URL `https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/unsubscribe-recipient.md) for the provider-specific parameters and requirements.

