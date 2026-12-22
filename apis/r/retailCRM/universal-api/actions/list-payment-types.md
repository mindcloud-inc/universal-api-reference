# retailCRM: List Payment Types

Retrieves payment types from retailCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/list-payment-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a retailCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/list-payment-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/retailCRM/actions/list-payment-types/run', {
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
      "active": true,
      "code": "string",
      "defaultForApi": true,
      "defaultForCrm": true,
      "deliveryTypes": [
        "string"
      ],
      "name": "Ava Chen",
      "paymentStatuses": [
        "string"
      ],
      "sites": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `code` | string |  |
| `defaultForApi` | boolean |  |
| `defaultForCrm` | boolean |  |
| `deliveryTypes[]` | string |  |
| `name` | string |  |
| `paymentStatuses[]` | string |  |
| `sites` | array |  |

## Native endpoint

Through the native retailCRM API, this operation is `GET /reference/payment-types` (base URL `{{credentials.accountUrl}}/api/v5`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-types.md) for the provider-specific parameters and requirements.

