# QuickFile: Get Client



```
POST https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/get-client/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuickFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/get-client/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quickFile/actions/get-client/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | number | yes | The QuickFile ClientID to retrieve. |
| `returnAddress` | boolean | no | When true, includes the client postal address. Default: `true`. |
| `returnVatDetails` | boolean | no | When true, includes VAT number and EC status. Default: `true`. |
| `returnPreferences` | boolean | no | When true, includes QuickFile client preferences. Default: `true`. |
| `returnClientContacts` | boolean | no | When true, includes associated client contacts. Default: `true`. |
| `returnFinancials` | boolean | no | When true, includes balances and credits on account. Default: `true`. |
| `returnGoCardlessDetails` | boolean | no | When true, includes GoCardless pre-auth details when available. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "clientId": 1,
      "email": "ava@example.com",
      "name": "Ava Chen",
      "phone": "string",
      "vatNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number | Current client balance. |
| `clientId` | number | QuickFile client identifier. |
| `email` | string | Primary client email. |
| `name` | string | Client display name. |
| `phone` | string | Primary client phone number. |
| `vatNumber` | string | Client VAT number. |

## Native endpoint

Through the native QuickFile API, this operation is `POST /client/get` (base URL `https://api.quickfile.co.uk/1_2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-client.md) for the provider-specific parameters and requirements.

