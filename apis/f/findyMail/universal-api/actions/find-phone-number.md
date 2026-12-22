# FindyMail: Find Phone Number

Finds a phone number in FindyMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-phone-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FindyMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-phone-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "linkedinUrl": "https://linkedin.com/in/johndoe"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/findyMail/actions/find-phone-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "linkedinUrl": "https://linkedin.com/in/johndoe"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `linkedinUrl` | string | yes | LinkedIn profile URL for the person whose direct phone number should be found. Example: `https://linkedin.com/in/johndoe`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "line_type": "string",
      "phone": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `line_type` | string | Phone line type returned by FindyMail. |
| `phone` | string | Direct phone number found for the LinkedIn profile, or null when no phone number is found. |

## Native endpoint

Through the native FindyMail API, this operation is `POST /api/search/phone` (base URL `https://app.findymail.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-phone-number.md) for the provider-specific parameters and requirements.

