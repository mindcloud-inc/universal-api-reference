# Enrich.so: Look Up a Professional Profile by Email

Retrieves a professional profile by email from Enrich.so.

```
POST https://connect.mindcloud.co/v2/universal/apps/enrich/actions/look-up-professional-profile-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Enrich.so `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/enrich/actions/look-up-professional-profile-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "sarah.chen@stripe.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/enrich/actions/look-up-professional-profile-by-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "sarah.chen@stripe.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to look up. Default: `sarah.chen@stripe.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "fullName": "Ava Chen",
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
| `company` | string | Current company name. |
| `email` | string | Email address used for the lookup. |
| `firstName` | string | Person first name. |
| `fullName` | string | Person full name. |
| `lastName` | string | Person last name. |
| `linkedin` | string | LinkedIn profile URL. |
| `location` | string | Person location. |
| `title` | string | Current job title. |

## Native endpoint

Through the native Enrich.so API, this operation is `POST /reverse-lookup/lookup` (base URL `https://dev.enrich.so/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/look-up-professional-profile-by-email.md) for the provider-specific parameters and requirements.

