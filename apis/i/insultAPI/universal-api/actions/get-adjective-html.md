# Insult API: Get Adjective HTML



```
POST https://connect.mindcloud.co/v2/universal/apps/insultAPI/actions/get-adjective-html/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Insult API `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/insultAPI/actions/get-adjective-html/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/insultAPI/actions/get-adjective-html/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Insult API API returns.

## Native endpoint

Through the native Insult API API, this operation is `GET /adjective.html` (base URL `https://insult.mattbas.org/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-adjective-html.md) for the provider-specific parameters and requirements.

