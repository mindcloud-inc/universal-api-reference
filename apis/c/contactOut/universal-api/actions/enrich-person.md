# ContactOut: Enrich Person

Retrieves a person's profile from ContactOut using multiple identifiers.

```
POST https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/enrich-person/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContactOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/enrich-person/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/enrich-person/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `company` | string | no | Company name or names. |
| `email` | string | no | Email address of the person. |
| `full_name` | string | no | Full name of the person to enrich. |
| `linkedin_url` | string | no | LinkedIn profile URL of the person. |
| `include` | string | no | Optional contact data to include, such as work_email, personal_email, or phone. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "profile": {
        "company": {
          "domain": "string",
          "name": "Ava Chen"
        },
        "email": "ava@example.com",
        "full_name": "Ava Chen",
        "headline": "string",
        "personal_email": "ava@example.com",
        "phone": "string",
        "url": "https://example.com",
        "work_email": "ava@example.com"
      },
      "status_code": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `profile.company.domain` | string |  |
| `profile.company.name` | string |  |
| `profile.email` | string |  |
| `profile.full_name` | string |  |
| `profile.headline` | string |  |
| `profile.personal_email` | string |  |
| `profile.phone` | string |  |
| `profile.url` | string |  |
| `profile.work_email` | string |  |
| `status_code` | number |  |

## Native endpoint

Through the native ContactOut API, this operation is `POST /v1/people/enrich` (base URL `https://api.contactout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-person.md) for the provider-specific parameters and requirements.

