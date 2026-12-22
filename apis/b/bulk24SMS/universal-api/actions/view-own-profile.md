# Bulk24SMS: View Own Profile

Retrieves your user profile from Bulk24SMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulk24SMS/actions/view-own-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulk24SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulk24SMS/actions/view-own-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulk24SMS/actions/view-own-profile/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bulk24SMS API returns.

## Native endpoint

Through the native Bulk24SMS API, this operation is `GET` (base URL `https://api.bulk24sms.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-own-profile.md) for the provider-specific parameters and requirements.

