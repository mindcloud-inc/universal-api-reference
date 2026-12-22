# Frappe: Call DocType Controller Method V2 (POST)

Calls a Frappe DocType controller method with POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/frappe/actions/call-doctype-controller-method-v2-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frappe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frappe/actions/call-doctype-controller-method-v2-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frappe/actions/call-doctype-controller-method-v2-post/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Frappe API returns.

## Native endpoint

Through the native Frappe API, this operation is `POST /api/v2/method/{{arguments.doctype}}/{{arguments.methodName}}` (base URL `{{credentials.siteUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/call-doctype-controller-method-v2-post.md) for the provider-specific parameters and requirements.

