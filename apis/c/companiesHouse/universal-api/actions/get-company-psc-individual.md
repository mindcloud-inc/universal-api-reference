# Companies House: Get Company PSC Individual

Retrieves an individual person with significant control notification from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-psc-individual/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-psc-individual/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyNumber": "string",
    "pscId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-psc-individual/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyNumber": "string",
      "pscId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyNumber` | string | yes | The company number. |
| `pscId` | string | yes | The PSC ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "ceased_on": "string",
      "country_of_residence": "string",
      "date_of_birth": {},
      "etag": "string",
      "identity_verification_details": {},
      "kind": "string",
      "links": {},
      "name": "Ava Chen",
      "name_elements": {},
      "nationality": "string",
      "natures_of_control": [
        "string"
      ],
      "notified_on": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object |  |
| `ceased_on` | string |  |
| `country_of_residence` | string |  |
| `date_of_birth` | object |  |
| `etag` | string |  |
| `identity_verification_details` | object |  |
| `kind` | string |  |
| `links` | object |  |
| `name` | string |  |
| `name_elements` | object |  |
| `nationality` | string |  |
| `natures_of_control` | array |  |
| `notified_on` | string |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/persons-with-significant-control/individual/:psc_id` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-psc-individual.md) for the provider-specific parameters and requirements.

