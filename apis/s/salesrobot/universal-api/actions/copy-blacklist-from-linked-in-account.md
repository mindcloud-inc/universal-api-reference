# Salesrobot: Copy Blacklist From LinkedIn Account



```
POST https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/copy-blacklist-from-linked-in-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Salesrobot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/copy-blacklist-from-linked-in-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/salesrobot/actions/copy-blacklist-from-linked-in-account/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Salesrobot API returns.

## Native endpoint

Through the native Salesrobot API, this operation is `POST /api/blacklist/copy_from_account` (base URL `https://api.boomtechinc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/copy-blacklist-from-linked-in-account.md) for the provider-specific parameters and requirements.

