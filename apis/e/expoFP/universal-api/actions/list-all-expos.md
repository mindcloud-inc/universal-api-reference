# ExpoFP: List All Expos



```
POST https://connect.mindcloud.co/v2/universal/apps/expoFP/actions/list-all-expos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ExpoFP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expoFP/actions/list-all-expos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expoFP/actions/list-all-expos/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ExpoFP API returns.

## Native endpoint

Through the native ExpoFP API, this operation is `POST /list-events` (base URL `https://app.expofp.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-expos.md) for the provider-specific parameters and requirements.

