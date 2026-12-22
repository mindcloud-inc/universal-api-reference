# Zendesk: Get Current User

Retrieves the current user from Zendesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/zendesk/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zendesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zendesk/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zendesk/actions/get-current-user/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticityToken": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "ianaTimeZone": "string",
      "id": 1,
      "locale": "string",
      "localeId": 1,
      "name": "Ava Chen",
      "organizationId": 1,
      "role": "string",
      "timeZone": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticityToken` | string |  |
| `createdAt` | date |  |
| `email` | string |  |
| `ianaTimeZone` | string |  |
| `id` | number |  |
| `locale` | string |  |
| `localeId` | number |  |
| `name` | string |  |
| `organizationId` | number |  |
| `role` | string |  |
| `timeZone` | string |  |
| `updatedAt` | date |  |
| `url` | string |  |
| `verified` | boolean |  |

## Native endpoint

Through the native Zendesk API, this operation is `GET /users/me.json` (base URL `https://{{credentials.subdomain}}.zendesk.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

