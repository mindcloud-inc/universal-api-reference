# ContactOut: Enrich Email With Work Email

Retrieves profile details and work email from ContactOut.

```
POST https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/enrich-email-with-work-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContactOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/enrich-email-with-work-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "person@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/enrich-email-with-work-email/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "person@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | The email address to enrich. Example: `person@example.com`. |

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
        "fullName": "Ava Chen",
        "linkedinUrl": "https://example.com",
        "phone": "string",
        "workEmail": "ava@example.com",
        "workEmailStatus": "ava@example.com"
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
| `profile.fullName` | string |  |
| `profile.linkedinUrl` | string |  |
| `profile.phone` | string |  |
| `profile.workEmail` | string |  |
| `profile.workEmailStatus` | string |  |
| `status_code` | number |  |

## Native endpoint

Through the native ContactOut API, this operation is `GET /v1/email/enrich` (base URL `https://api.contactout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/enrich-email-with-work-email.md) for the provider-specific parameters and requirements.

