# ContactOut: Get LinkedIn Contact Info With Phone

Retrieves contact details and phone for a LinkedIn profile from ContactOut.

```
POST https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-linked-in-contact-info-with-phone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContactOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-linked-in-contact-info-with-phone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profile": "https://www.linkedin.com/in/example-person"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-linked-in-contact-info-with-phone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profile": "https://www.linkedin.com/in/example-person"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `profile` | string | yes | The full LinkedIn profile URL. Example: `https://www.linkedin.com/in/example-person`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "profile": {
        "email": "ava@example.com",
        "github": "string",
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
| `profile.email` | string |  |
| `profile.github` | string |  |
| `profile.personal_email` | string |  |
| `profile.phone` | string |  |
| `profile.url` | string |  |
| `profile.work_email` | string |  |
| `status_code` | number |  |

## Native endpoint

Through the native ContactOut API, this operation is `GET /v1/people/linkedin` (base URL `https://api.contactout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linked-in-contact-info-with-phone.md) for the provider-specific parameters and requirements.

