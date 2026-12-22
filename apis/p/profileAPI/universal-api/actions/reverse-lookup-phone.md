# profileAPI: Reverse Lookup Phone

Finds a person in profileAPI by phone number.

```
POST https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/reverse-lookup-phone/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a profileAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/reverse-lookup-phone/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "phone": "+1234567890"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/reverse-lookup-phone/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "phone": "+1234567890"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `phone` | string | yes | E.164 phone number to reverse lookup. Example: `+1234567890`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "linkedInUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `linkedInUrl` | string |  |

## Native endpoint

Through the native profileAPI API, this operation is `POST /phone-contacts/reverse-lookup` (base URL `https://api.profileapi.com/2024-03-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-lookup-phone.md) for the provider-specific parameters and requirements.

