# Fabric: Get My Profile

Retrieves your profile from Fabric.

```
POST https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-my-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fabric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-my-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fabric/actions/get-my-profile/run', {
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
      "createdAt": "string",
      "email": "ava@example.com",
      "emailIngestionAddress": "ava@example.com",
      "groups": [
        {}
      ],
      "id": "string",
      "modifiedAt": "string",
      "name": "Ava Chen",
      "onboarding": {},
      "pictureUrlCdn": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `email` | string |  |
| `emailIngestionAddress` | string |  |
| `groups` | array<object> |  |
| `id` | string |  |
| `modifiedAt` | string |  |
| `name` | string |  |
| `onboarding` | object |  |
| `pictureUrlCdn` | string |  |

## Native endpoint

Through the native Fabric API, this operation is `GET /v2/users/me` (base URL `https://api.fabric.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-my-profile.md) for the provider-specific parameters and requirements.

