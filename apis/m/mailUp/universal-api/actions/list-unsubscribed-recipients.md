# MailUp: List Unsubscribed Recipients

Retrieves unsubscribed recipients from a MailUp list.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/list-unsubscribed-recipients/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/list-unsubscribed-recipients/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idList": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/list-unsubscribed-recipients/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idList": 1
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "fields": [
        {}
      ],
      "idRecipient": 1,
      "mobileNumber": "string",
      "mobilePrefix": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `fields` | array<object> |  |
| `idRecipient` | number |  |
| `mobileNumber` | string |  |
| `mobilePrefix` | string |  |
| `name` | string |  |

## Native endpoint

Through the native MailUp API, this operation is `GET Console/List/:id_List/Recipients/Unsubscribed` (base URL `https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-unsubscribed-recipients.md) for the provider-specific parameters and requirements.

