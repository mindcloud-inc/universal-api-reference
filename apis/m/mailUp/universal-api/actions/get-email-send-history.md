# MailUp: Get Email Send History

Retrieves send history for a MailUp email.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-email-send-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-email-send-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "idList": 1,
    "idMessage": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/get-email-send-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "idList": 1,
      "idMessage": 1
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
| `idMessage` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "endDate": "string",
      "id": 1,
      "idMessage": 1,
      "kbTransferred": 1,
      "recipients": 1,
      "senderEmail": "ava@example.com",
      "senderName": "Ava Chen",
      "startDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `endDate` | string |  |
| `id` | number |  |
| `idMessage` | number |  |
| `kbTransferred` | number |  |
| `recipients` | number |  |
| `senderEmail` | string |  |
| `senderName` | string |  |
| `startDate` | string |  |

## Native endpoint

Through the native MailUp API, this operation is `GET Console/List/:id_List/Email/:id_Message/SendHistory` (base URL `https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-send-history.md) for the provider-specific parameters and requirements.

