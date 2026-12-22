# ContactOut: Get LinkedIn Contact Info

Retrieves contact details for a LinkedIn profile from ContactOut.

```
POST https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-linked-in-contact-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContactOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-linked-in-contact-info/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/get-linked-in-contact-info/run', {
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
| `include_phone` | string | no | Set to true to request phone data. |
| `profile` | string | yes | The full LinkedIn profile URL. Example: `https://www.linkedin.com/in/example-person`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "profile": {},
      "status_code": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | API response message. |
| `profile` | object | LinkedIn contact profile with revealed contact fields. |
| `status_code` | number | HTTP-style status code returned by ContactOut. |

## Native endpoint

Through the native ContactOut API, this operation is `GET /v1/people/linkedin` (base URL `https://api.contactout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-linked-in-contact-info.md) for the provider-specific parameters and requirements.

