# ServiceTitan: List Customer Contact

Retrieves contacts from ServiceTitan for a customer.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-customer-contact/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-customer-contact/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-customer-contact/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customerId` | string | yes |  |
| `includeTotal` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "string",
      "id": 1,
      "memo": {},
      "modifiedOn": "string",
      "phoneSettings": {},
      "preferences": {
        "invoiceStatementNotification": true,
        "jobRemindersEnabled": true,
        "marketingUpdatesEnabled": true
      },
      "type": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | string |  |
| `id` | number |  |
| `memo` | object |  |
| `modifiedOn` | string |  |
| `phoneSettings` | object |  |
| `preferences.invoiceStatementNotification` | boolean |  |
| `preferences.jobRemindersEnabled` | boolean |  |
| `preferences.marketingUpdatesEnabled` | boolean |  |
| `type` | string |  |
| `value` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET crm/v2/tenant/{{credentials.tenant}}/customers/:customerId/contacts` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-customer-contact.md) for the provider-specific parameters and requirements.

