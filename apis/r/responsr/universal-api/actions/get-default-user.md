# Responsr: Get Default User



```
POST https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-default-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Responsr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-default-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/responsr/actions/get-default-user/run', {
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
      "email": "ava@example.com",
      "firstName": "Ava",
      "groups": [
        {}
      ],
      "lastName": "Chen",
      "preferredLanguageId": 1,
      "projectParticipation": [
        {}
      ],
      "role": "string",
      "useBrowserLanguage": true,
      "useExtendedSession": true,
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string |  |
| `firstName` | string |  |
| `groups` | array<object> |  |
| `lastName` | string |  |
| `preferredLanguageId` | number |  |
| `projectParticipation` | array<object> |  |
| `role` | string |  |
| `useBrowserLanguage` | boolean |  |
| `useExtendedSession` | boolean |  |
| `userName` | string |  |

## Native endpoint

Through the native Responsr API, this operation is `GET /api/v1.0/users/default` (base URL `https://app.responsr.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-default-user.md) for the provider-specific parameters and requirements.

