# Enrich.so: Cascading ICP People Search

Finds people in Enrich.so by cascading ICP filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/cascading-icp-people-search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/cascading-icp-people-search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyLinkedinUrl": "https://www.linkedin.com/company/stripe/"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/cascading-icp-people-search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyLinkedinUrl": "https://www.linkedin.com/company/stripe/"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyLinkedinUrl` | string | yes | LinkedIn company URL to search. Default: `https://www.linkedin.com/company/stripe/`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cascade[]` | array<object> | no | Optional cascade filter levels. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen",
      "linkedin": "https://example.com",
      "location": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | string | Company name. |
| `email` | string | Email address, when included. |
| `firstName` | string | Person first name. |
| `lastName` | string | Person last name. |
| `linkedin` | string | LinkedIn profile URL. |
| `location` | string | Person location. |
| `title` | string | Person job title. |

## Native endpoint

Through the native Enrich.so API, this operation is `POST /people-search/waterfall-icp-search` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cascading-icp-people-search.md) for the provider-specific parameters and requirements.

