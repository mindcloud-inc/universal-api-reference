# easybill: Get Serial Number

Retrieves a serial number from easybill by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/easybill/actions/get-serial-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a easybill `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easybill/actions/get-serial-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easybill/actions/get-serial-number/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native easybill API returns.

## Native endpoint

Through the native easybill API, this operation is `GET /serial-numbers/{id}` (base URL `https://api.easybill.de/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-serial-number.md) for the provider-specific parameters and requirements.

