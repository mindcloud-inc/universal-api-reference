# Smartcat: Get Account

Retrieves account details from the current Smartcat account.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/get-account/run', {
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
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "endCustomerValue": "string",
      "id": "string",
      "interInstallationAccountId": "string",
      "isDisabled": true,
      "isPersonal": true,
      "name": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dateCreated` | date | Account creation timestamp |
| `endCustomerValue` | string | Account customer-value segment |
| `id` | string | Smartcat account ID |
| `interInstallationAccountId` | string | Inter-installation account ID |
| `isDisabled` | boolean | Whether the account is disabled |
| `isPersonal` | boolean | Whether the account is personal |
| `name` | string | Account display name |
| `type` | string | Smartcat account type |

## Native endpoint

Through the native Smartcat API, this operation is `GET /api/integration/v1/account` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account.md) for the provider-specific parameters and requirements.

