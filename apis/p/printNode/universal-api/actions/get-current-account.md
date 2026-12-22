# PrintNode: Get Current Account

Retrieves current account details from PrintNode.

```
POST https://connect.mindcloud.co/v2/universal/apps/printNode/actions/get-current-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PrintNode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/printNode/actions/get-current-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/printNode/actions/get-current-account/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "canCreateSubAccounts": true,
      "email": "ava@example.com",
      "firstname": "Ava",
      "id": 1,
      "lastname": "Chen",
      "numComputers": 1,
      "permissions": [
        "string"
      ],
      "state": "string",
      "totalPrints": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canCreateSubAccounts` | boolean | Whether the account can create sub-accounts. |
| `email` | string | Account email address. |
| `firstname` | string | Account first name. |
| `id` | number | PrintNode account ID. |
| `lastname` | string | Account last name. |
| `numComputers` | number | Number of computers connected to the account. |
| `permissions` | array<string> | PrintNode permissions granted to the account. |
| `state` | string | Account state. |
| `totalPrints` | number | Total prints processed by the account. |

## Native endpoint

Through the native PrintNode API, this operation is `GET /whoami` (base URL `https://api.printnode.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-account.md) for the provider-specific parameters and requirements.

