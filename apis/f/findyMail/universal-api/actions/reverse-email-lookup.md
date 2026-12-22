# FindyMail: Reverse Email Lookup

Finds contact details in FindyMail by email address.

```
POST https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/reverse-email-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FindyMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/reverse-email-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "john@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/reverse-email-lookup/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "john@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Email address to look up. Example: `john@example.com`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `withProfile` | boolean | no | When true, include full profile enrichment; this uses 2 credits instead of 1. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "companyName": "Ava Chen",
      "fullName": "Ava Chen",
      "headline": "string",
      "jobTitle": "string",
      "linkedin_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `companyName` | string | Current company name returned when profile enrichment is requested and available. |
| `fullName` | string | Full name returned when profile enrichment is requested and available. |
| `headline` | string | Profile headline returned when profile enrichment is requested and available. |
| `jobTitle` | string | Current job title returned when profile enrichment is requested and available. |
| `linkedin_url` | string | LinkedIn URL found for the email address, or null when none is found. |

## Native endpoint

Through the native FindyMail API, this operation is `POST /api/search/reverse-email` (base URL `https://app.findymail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-email-lookup.md) for the provider-specific parameters and requirements.

