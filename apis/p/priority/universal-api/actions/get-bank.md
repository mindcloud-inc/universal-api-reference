# Priority: Get Bank

Retrieves a bank from Priority.

```
POST https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-bank/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Priority `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-bank/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bankCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/priority/actions/get-bank/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bankCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bankCode` | string | yes | Priority bank code key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BANKCODE": "string",
      "BANKENAME": "Ava Chen",
      "BANKNAME": "Ava Chen",
      "FIBIFLAG": "string",
      "INACTIVE": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BANKCODE` | string |  |
| `BANKENAME` | string |  |
| `BANKNAME` | string |  |
| `FIBIFLAG` | string |  |
| `INACTIVE` | string |  |

## Native endpoint

Through the native Priority API, this operation is `GET /BANKS(BANKCODE=':bankCode')` (base URL `https://t.eu.priority-connect.online/odata/Priority/tabbtd38.ini/usdemo`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bank.md) for the provider-specific parameters and requirements.

