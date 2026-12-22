# Companies House: Get Company PSC Super Secure

Retrieves a super secure person with significant control from Companies House.

```
POST https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-psc-super-secure/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Companies House `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-psc-super-secure/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyNumber": "string",
    "superSecureId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companiesHouse/actions/get-company-psc-super-secure/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyNumber": "string",
      "superSecureId": "string"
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
| `superSecureId` | string | yes | The super secure PSC ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ceased": true,
      "description": "string",
      "etag": "string",
      "identity_verification_details": {},
      "kind": "string",
      "links": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ceased` | boolean |  |
| `description` | string |  |
| `etag` | string |  |
| `identity_verification_details` | object |  |
| `kind` | string |  |
| `links` | object |  |

## Native endpoint

Through the native Companies House API, this operation is `GET /company/:company_number/persons-with-significant-control/super-secure/:super_secure_id` (base URL `https://api.company-information.service.gov.uk`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-psc-super-secure.md) for the provider-specific parameters and requirements.

