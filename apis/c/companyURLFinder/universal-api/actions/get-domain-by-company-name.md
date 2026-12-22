# Company URL Finder: Get Domain by Company Name

Finds a company's domain in Company URL Finder by company name.

```
POST https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/get-domain-by-company-name/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Company URL Finder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/get-domain-by-company-name/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "company_name": "Ava Chen",
    "country_code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/get-domain-by-company-name/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "company_name": "Ava Chen",
      "country_code": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company_name` | string | yes | Company name. |
| `country_code` | string | yes | Two-letter country code. When set, results are limited to that country. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "domain": "string",
      "exists": true,
      "remainingCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `domain` | string | Verified company website domain returned by Company URL Finder. |
| `exists` | boolean | Whether a matching company website domain was found. |
| `remainingCredits` | number | Remaining Company URL Finder credits after the lookup. |

## Native endpoint

Through the native Company URL Finder API, this operation is `POST /v2/services/name_to_domain` (base URL `https://api.companyurlfinder.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-domain-by-company-name.md) for the provider-specific parameters and requirements.

