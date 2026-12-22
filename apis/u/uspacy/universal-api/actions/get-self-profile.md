# Uspacy: Get Self Profile

Retrieves the authenticated user profile from Uspacy.

```
POST https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/get-self-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uspacy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/get-self-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/get-self-profile/run', {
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
      "active": true,
      "firstName": "Ava",
      "id": 1,
      "isOnline": true,
      "lastName": "Chen",
      "lastSeenAt": "2026-05-07T12:00:00.000Z",
      "registered": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `firstName` | string |  |
| `id` | number |  |
| `isOnline` | boolean |  |
| `lastName` | string |  |
| `lastSeenAt` | date |  |
| `registered` | boolean |  |

## Native endpoint

Through the native Uspacy API, this operation is `GET /company/v1/users/me` (base URL `https://{{credentials.site}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-self-profile.md) for the provider-specific parameters and requirements.

