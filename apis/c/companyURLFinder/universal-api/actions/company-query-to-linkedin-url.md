# Company URL Finder: Company Query to LinkedIn URL

Finds a company's LinkedIn URL in Company URL Finder.

```
POST https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/company-query-to-linkedin-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Company URL Finder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/company-query-to-linkedin-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/companyURLFinder/actions/company-query-to-linkedin-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Lookup query passed to Company URL Finder. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "exists": true,
      "linkedinUrl": "https://example.com",
      "remainingCredits": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exists` | boolean | Whether a matching LinkedIn company URL was found for the submitted query. |
| `linkedinUrl` | string | LinkedIn company URL returned by Company URL Finder for the submitted query. |
| `remainingCredits` | number | Remaining Company URL Finder credits after the lookup. |

## Native endpoint

Through the native Company URL Finder API, this operation is `POST /v2/services/name_to_linkedin` (base URL `https://api.companyurlfinder.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/company-query-to-linkedin-url.md) for the provider-specific parameters and requirements.

