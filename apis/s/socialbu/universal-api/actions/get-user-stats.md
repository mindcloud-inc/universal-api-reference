# Socialbu: Get User Stats

Retrieves user stats from SocialBu insights.

```
POST https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/get-user-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Socialbu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/get-user-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/socialbu/actions/get-user-stats/run', {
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
      "inactiveAccounts": 1,
      "unreadFeeds": 1,
      "userAutomations": 1,
      "userFailedPosts": 1,
      "userPendingPosts": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inactiveAccounts` | number |  |
| `unreadFeeds` | number |  |
| `userAutomations` | number |  |
| `userFailedPosts` | number |  |
| `userPendingPosts` | number |  |

## Native endpoint

Through the native Socialbu API, this operation is `GET /insights/stats` (base URL `https://socialbu.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-stats.md) for the provider-specific parameters and requirements.

