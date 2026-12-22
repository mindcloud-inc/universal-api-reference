# wtfismyip: Get Runner IP Information as YAML



```
POST https://connect.mindcloud.co/v2/universal/apps/wtfismyip/actions/get-runner-ip-information-as-yaml/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a wtfismyip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wtfismyip/actions/get-runner-ip-information-as-yaml/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wtfismyip/actions/get-runner-ip-information-as-yaml/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native wtfismyip API returns.

## Native endpoint

Through the native wtfismyip API, this operation is `GET /yaml` (base URL `https://wtfismyip.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-runner-ip-information-as-yaml.md) for the provider-specific parameters and requirements.

