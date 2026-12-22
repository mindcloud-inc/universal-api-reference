# EchtPost Postcards: Get Credits

Retrieves your account balance from EchtPost Postcards.

```
POST https://connect.mindcloud.co/v2/universal/apps/echtPostPostcards/actions/get-credits/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EchtPost Postcards `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/echtPostPostcards/actions/get-credits/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/echtPostPostcards/actions/get-credits/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EchtPost Postcards API returns.

## Native endpoint

Through the native EchtPost Postcards API, this operation is `GET /credits` (base URL `https://api.echtpost.de/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-credits.md) for the provider-specific parameters and requirements.

