# ServiceTitan: Get Payment Terms

Retrieves payment terms from ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-payment-terms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-payment-terms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-payment-terms/run', {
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
      "createdOn": "2026-05-07T12:00:00.000Z",
      "dueDay": 1,
      "dueDayType": "string",
      "id": 1,
      "inUse": true,
      "isCustomerDefault": true,
      "isVendorDefault": true,
      "modifiedOn": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `createdOn` | date |  |
| `dueDay` | number |  |
| `dueDayType` | string |  |
| `id` | number |  |
| `inUse` | boolean |  |
| `isCustomerDefault` | boolean |  |
| `isVendorDefault` | boolean |  |
| `modifiedOn` | date |  |
| `name` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET accounting/v2/tenant/{{credentials.tenant}}/payment-terms` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payment-terms.md) for the provider-specific parameters and requirements.

