# OnlineCheckWriter: Get Payee

Retrieves details for a specific payee.

```
POST https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/get-payee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OnlineCheckWriter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/get-payee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "payeeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onlineCheckWriter/actions/get-payee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "payeeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `payeeId` | string | yes | The payee identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "address1": "string",
        "address2": "string",
        "city": "string",
        "company": "string",
        "country": {},
        "dob": {},
        "email": {},
        "entityType": {},
        "id": "string",
        "name": "Ava Chen",
        "nickName": {},
        "phone": {},
        "state": "string",
        "zip": "string"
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
| `data.address1` | string |  |
| `data.address2` | string |  |
| `data.city` | string |  |
| `data.company` | string |  |
| `data.country` | object |  |
| `data.dob` | object |  |
| `data.email` | object |  |
| `data.entityType` | object |  |
| `data.id` | string |  |
| `data.name` | string |  |
| `data.nickName` | object |  |
| `data.phone` | object |  |
| `data.state` | string |  |
| `data.zip` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native OnlineCheckWriter API, this operation is `GET /payees/:payeeId` (base URL `https://test.onlinecheckwriter.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payee.md) for the provider-specific parameters and requirements.

