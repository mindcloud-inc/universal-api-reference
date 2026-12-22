# Inoreader: Get User Information

Retrieves the current user information from Inoreader.

```
POST https://connect.mindcloud.co/v2/universal/apps/inoreader/actions/get-user-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Inoreader `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inoreader/actions/get-user-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inoreader/actions/get-user-information/run', {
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
      "isBloggerUser": true,
      "isMultiLoginEnabled": true,
      "signupTimeSec": 1,
      "userEmail": "ava@example.com",
      "userId": "string",
      "userName": "Ava Chen",
      "userProfileId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isBloggerUser` | boolean | Whether the account is marked as a blogger user. |
| `isMultiLoginEnabled` | boolean | Whether multi-login is enabled for the user. |
| `signupTimeSec` | number | The signup timestamp in Unix seconds. |
| `userEmail` | string | The email address on the connected Inoreader account. |
| `userId` | string | The Inoreader user identifier. |
| `userName` | string | The Inoreader username. |
| `userProfileId` | string | The profile identifier for the current user. |

## Native endpoint

Through the native Inoreader API, this operation is `GET /user-info` (base URL `https://www.inoreader.com/reader/api/0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-information.md) for the provider-specific parameters and requirements.

