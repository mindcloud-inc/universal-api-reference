# Rillion Prime Pay: List Payment Tenant Company Configurations



```
POST https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-tenant-company-configurations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rillion Prime Pay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-tenant-company-configurations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payment-tenant-company-configurations/run', {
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
      "tenantCompanies": [
        {
          "company": "string",
          "companyId": "string",
          "configuration": {
            "bankAccountIdentifier": 1,
            "buyerId": "string",
            "buyerName": "Ava Chen",
            "companyId": "string",
            "oldBuyerId": {},
            "primeBuyerId": {},
            "startDate": "string"
          },
          "name": "Ava Chen",
          "tenantId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tenantCompanies[].company` | string |  |
| `tenantCompanies[].companyId` | string |  |
| `tenantCompanies[].configuration.bankAccountIdentifier` | number |  |
| `tenantCompanies[].configuration.buyerId` | string |  |
| `tenantCompanies[].configuration.buyerName` | string |  |
| `tenantCompanies[].configuration.companyId` | string |  |
| `tenantCompanies[].configuration.oldBuyerId` | object |  |
| `tenantCompanies[].configuration.primeBuyerId` | object |  |
| `tenantCompanies[].configuration.startDate` | string |  |
| `tenantCompanies[].name` | string |  |
| `tenantCompanies[].tenantId` | string |  |

## Native endpoint

Through the native Rillion Prime Pay API, this operation is `GET /payment/configuration/tenant/company` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-tenant-company-configurations.md) for the provider-specific parameters and requirements.

