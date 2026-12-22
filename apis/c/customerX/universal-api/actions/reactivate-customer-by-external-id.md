# CustomerX: Reactivate Customer By External ID

Reactivates an existing customer in CustomerX by external ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerX/actions/reactivate-customer-by-external-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CustomerX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerX/actions/reactivate-customer-by-external-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerX/actions/reactivate-customer-by-external-id/run', {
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
      "cancellation_date": "string",
      "cep": "string",
      "city": "string",
      "cnpj_cpf": "string",
      "company_name": "Ava Chen",
      "complement": "string",
      "contract_status": "string",
      "country": "string",
      "date_register": "string",
      "district": "string",
      "email": "ava@example.com",
      "external_id_client": "string",
      "group": "string",
      "id": 1,
      "ie_rg": "string",
      "number": "string",
      "state": "string",
      "street": "string",
      "trading_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancellation_date` | string |  |
| `cep` | string |  |
| `city` | string |  |
| `cnpj_cpf` | string |  |
| `company_name` | string |  |
| `complement` | string |  |
| `contract_status` | string |  |
| `country` | string |  |
| `date_register` | string |  |
| `district` | string |  |
| `email` | string |  |
| `external_id_client` | string |  |
| `group` | string |  |
| `id` | number |  |
| `ie_rg` | string |  |
| `number` | string |  |
| `state` | string |  |
| `street` | string |  |
| `trading_name` | string |  |

## Native endpoint

Through the native CustomerX API, this operation is `PUT /api/v1/clients/[:external_id_client]/reactivate` (base URL `https://sandbox.api.customerx.com.br`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reactivate-customer-by-external-id.md) for the provider-specific parameters and requirements.

