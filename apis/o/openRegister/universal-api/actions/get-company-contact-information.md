# OpenRegister: Get Company Contact Information

Retrieves a company's contact information from OpenRegister.

```
POST https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-company-contact-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenRegister `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-company-contact-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "DE-HRB-D2601-145602"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/get-company-contact-information/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "DE-HRB-D2601-145602"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | string | yes | Unique company identifier. Example: `DE-HRB-D2601-145602`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "phone": "string",
      "source_url": "https://example.com",
      "vat_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Email address when available. |
| `phone` | string | Phone number when available. |
| `source_url` | string | Source URL for web contact data. |
| `vat_id` | string | VAT ID when available. |

## Native endpoint

Through the native OpenRegister API, this operation is `GET /v0/company/:company_id/contact` (base URL `https://api.openregister.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-contact-information.md) for the provider-specific parameters and requirements.

