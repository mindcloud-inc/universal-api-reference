# RoboAuditor: Delete Domain Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/delete-domain-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RoboAuditor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/delete-domain-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/delete-domain-settings/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native RoboAuditor API returns.

## Native endpoint

Through the native RoboAuditor API, this operation is `DELETE /domain-settings/` (base URL `https://app.siteauditor.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-domain-settings.md) for the provider-specific parameters and requirements.

