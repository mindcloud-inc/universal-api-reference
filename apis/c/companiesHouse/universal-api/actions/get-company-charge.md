# Companies House: Get Company Charge

Retrieves a company charge from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-charge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-charge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "chargeId": "string",
    "companyNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-charge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "chargeId": "string",
      "companyNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `chargeId` | string | yes | The charge ID. |
| `companyNumber` | string | yes | The company number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "charge_number": 1,
      "classification": {},
      "created_on": "string",
      "delivered_on": "string",
      "etag": "string",
      "links": {},
      "particulars": {},
      "persons_entitled": [
        "string"
      ],
      "secured_details": {},
      "status": "string",
      "transactions": [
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
| `charge_number` | number |  |
| `classification` | object |  |
| `created_on` | string |  |
| `delivered_on` | string |  |
| `etag` | string |  |
| `links` | object |  |
| `particulars` | object |  |
| `persons_entitled` | array |  |
| `secured_details` | object |  |
| `status` | string |  |
| `transactions` | array |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/charges/:charge_id` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-charge.md) for the provider-specific parameters and requirements.

