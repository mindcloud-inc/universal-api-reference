# profileAPI: Reverse Lookup Email

Finds a person in profileAPI by email address.

```
POST https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/reverse-lookup-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a profileAPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/reverse-lookup-email/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profileAPI/actions/reverse-lookup-email/run', {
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
| `email` | string | yes | Email address to reverse lookup. Example: `person@example.com`. |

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

Through the native profileAPI API, this operation is `POST /email-contacts/reverse-lookup` (base URL `https://api.profileapi.com/2024-03-01`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reverse-lookup-email.md) for the provider-specific parameters and requirements.

