# MailUp: List Recipient Opt-ins

Retrieves recipient opt-in details from a MailUp list.

```
POST https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/list-recipient-opt-ins/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MailUp `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/list-recipient-opt-ins/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailUp/actions/list-recipient-opt-ins/run', {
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
      "idRecipient": 1,
      "optinDate": "string",
      "optinRequestDate": "string",
      "optinRequestIp": "string",
      "optoutDate": "string",
      "optoutMsgId": 1,
      "optoutSubtype": 1,
      "optoutType": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `idRecipient` | number |  |
| `optinDate` | string |  |
| `optinRequestDate` | string |  |
| `optinRequestIp` | string |  |
| `optoutDate` | string |  |
| `optoutMsgId` | number |  |
| `optoutSubtype` | number |  |
| `optoutType` | number |  |
| `status` | string |  |

## Native endpoint

Through the native MailUp API, this operation is `GET Console/List/:id_List/Recipients/EmailOptins` (base URL `https://services.mailup.com/API/v1.1/Rest/ConsoleService.svc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recipient-opt-ins.md) for the provider-specific parameters and requirements.

