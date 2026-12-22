# Companies House: Get Company Profile

Retrieves a company profile from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyNumber": "00000006"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyNumber": "00000006"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyNumber` | string | yes | The company number. Example: `00000006`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accounts": {},
      "can_file": true,
      "company_name": "Ava Chen",
      "company_number": "string",
      "company_status": "string",
      "confirmation_statement": {},
      "date_of_creation": "string",
      "etag": "string",
      "has_been_liquidated": true,
      "has_charges": true,
      "has_insolvency_history": true,
      "has_super_secure_pscs": true,
      "jurisdiction": "string",
      "links": {},
      "registered_office_address": {},
      "sic_codes": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts` | object |  |
| `can_file` | boolean |  |
| `company_name` | string |  |
| `company_number` | string |  |
| `company_status` | string |  |
| `confirmation_statement` | object |  |
| `date_of_creation` | string |  |
| `etag` | string |  |
| `has_been_liquidated` | boolean |  |
| `has_charges` | boolean |  |
| `has_insolvency_history` | boolean |  |
| `has_super_secure_pscs` | boolean |  |
| `jurisdiction` | string |  |
| `links` | object |  |
| `registered_office_address` | object |  |
| `sic_codes` | array |  |
| `type` | string |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-profile.md) for the provider-specific parameters and requirements.

