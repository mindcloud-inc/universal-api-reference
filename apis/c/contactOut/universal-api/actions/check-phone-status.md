# ContactOut: Check Phone Status

Retrieves phone availability for a LinkedIn profile in ContactOut.

```
POST https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/check-phone-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ContactOut `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/check-phone-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/contactOut/actions/check-phone-status/run', {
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
| `profile` | string | yes | The full LinkedIn profile URL. Must begin with http and contain linkedin.com/in/ or linkedin.com/pub/. Example: `https://www.linkedin.com/in/example-person`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "profile": {
        "phone": true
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
| `profile.phone` | boolean |  |
| `status_code` | number |  |

## Native endpoint

Through the native ContactOut API, this operation is `GET /v1/people/linkedin/phone_status` (base URL `https://api.contactout.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-phone-status.md) for the provider-specific parameters and requirements.

