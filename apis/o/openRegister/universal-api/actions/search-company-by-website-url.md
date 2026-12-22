# OpenRegister: Search Company By Website URL

Finds a company in OpenRegister by website URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/search-company-by-website-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenRegister `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/search-company-by-website-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://openregister.de"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openRegister/actions/search-company-by-website-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://openregister.de"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Website URL to search for. Example: `https://openregister.de`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company_id": "string",
      "email": "ava@example.com",
      "phone": "string",
      "vat_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company_id` | string | Matched company ID. |
| `email` | string | Email address when available. |
| `phone` | string | Phone number when available. |
| `vat_id` | string | VAT ID when available. |

## Native endpoint

Through the native OpenRegister API, this operation is `GET /v0/search/lookup` (base URL `https://api.openregister.de`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-company-by-website-url.md) for the provider-specific parameters and requirements.

