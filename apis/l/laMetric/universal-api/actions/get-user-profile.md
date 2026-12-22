# LaMetric: Get User Profile

Retrieves the current user profile from LaMetric.

```
POST https://connect.mindcloud.co/v2/universal/apps/laMetric/actions/get-user-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaMetric `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/laMetric/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/laMetric/actions/get-user-profile/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LaMetric API returns.

## Native endpoint

Through the native LaMetric API, this operation is `GET /api/v2/users/me` (base URL `https://developer.lametric.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-profile.md) for the provider-specific parameters and requirements.

