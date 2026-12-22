# StoryChief: Get Current User

Retrieves the current user from StoryChief.

```
POST https://connect.mindcloud.co/v2/universal/apps/storyChief/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a StoryChief `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/storyChief/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/storyChief/actions/get-current-user/run', {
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
      "account": {
        "data": {
          "id": 1,
          "name": "Ava Chen"
        }
      },
      "email": "ava@example.com",
      "firstname": "Ava",
      "id": 1,
      "lastname": "Chen",
      "phone": "string",
      "profilePicture": {
        "data": {
          "alt": "string",
          "name": "Ava Chen",
          "sizes": {
            "full": "string",
            "large": "string",
            "regular": "string"
          },
          "url": "https://example.com"
        }
      },
      "role": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account.data.id` | number |  |
| `account.data.name` | string |  |
| `email` | string |  |
| `firstname` | string |  |
| `id` | number |  |
| `lastname` | string |  |
| `phone` | string |  |
| `profilePicture.data.alt` | string |  |
| `profilePicture.data.name` | string |  |
| `profilePicture.data.sizes.full` | string |  |
| `profilePicture.data.sizes.large` | string |  |
| `profilePicture.data.sizes.regular` | string |  |
| `profilePicture.data.url` | string |  |
| `role` | string |  |

## Native endpoint

Through the native StoryChief API, this operation is `GET /me` (base URL `https://api.storychief.io/1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

