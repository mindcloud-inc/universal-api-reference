# Seven: List Subaccounts

Retrieves subaccounts from Seven.

```
POST https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-subaccounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-subaccounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seven/actions/list-subaccounts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | no | The ID of a subaccount. This will give you only the data for a specific subaccount. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auto_topup": {
        "amount": "string",
        "threshold": "string"
      },
      "balance": "string",
      "company": "string",
      "contact": {
        "email": "ava@example.com",
        "name": "Ava Chen"
      },
      "id": "string",
      "total_usage": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auto_topup` | object |  |
| `auto_topup.amount` | string |  |
| `auto_topup.threshold` | string |  |
| `balance` | string |  |
| `company` | string |  |
| `contact` | object |  |
| `contact.email` | string |  |
| `contact.name` | string |  |
| `id` | string |  |
| `total_usage` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Seven API, this operation is `GET /subaccounts?action=read` (base URL `https://gateway.seven.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-subaccounts.md) for the provider-specific parameters and requirements.

