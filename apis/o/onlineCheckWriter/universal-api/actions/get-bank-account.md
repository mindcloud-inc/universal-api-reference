# OnlineCheckWriter: Get Bank Account

Retrieves details for a specific bank account.

```
POST https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/get-bank-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnlineCheckWriter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/get-bank-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bankAccountId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/get-bank-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bankAccountId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bankAccountId` | string | yes | The bank account identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "accountNumber": "string",
        "addressLine1": {},
        "addressLine2": {},
        "bankAccountId": "string",
        "bankId": "string",
        "city": {},
        "createdDate": "string",
        "id": "string",
        "isAchEnabled": true,
        "isVerified": true,
        "name": "Ava Chen",
        "nickName": "Ava Chen",
        "phone": {},
        "routingNumber": "string",
        "state": {},
        "webUrl": "https://example.com",
        "zip": {}
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.accountNumber` | string |  |
| `data.addressLine1` | object |  |
| `data.addressLine2` | object |  |
| `data.bankAccountId` | string |  |
| `data.bankId` | string |  |
| `data.city` | object |  |
| `data.createdDate` | string |  |
| `data.id` | string |  |
| `data.isAchEnabled` | boolean |  |
| `data.isVerified` | boolean |  |
| `data.name` | string |  |
| `data.nickName` | string |  |
| `data.phone` | object |  |
| `data.routingNumber` | string |  |
| `data.state` | object |  |
| `data.webUrl` | string |  |
| `data.zip` | object |  |
| `success` | boolean |  |

## Native endpoint

Through the native OnlineCheckWriter API, this operation is `GET /bankAccounts/:bankAccountId` (base URL `https://test.onlinecheckwriter.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-bank-account.md) for the provider-specific parameters and requirements.

