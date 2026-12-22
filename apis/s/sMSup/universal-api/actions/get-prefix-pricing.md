# SMSup: Get Prefix Pricing



```
POST https://connect.mindcloud.co/v2/universal/apps/sMSup/actions/get-prefix-pricing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSup `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSup/actions/get-prefix-pricing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "prefix": "34"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSup/actions/get-prefix-pricing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "prefix": "34"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `prefix` | string | yes | An international dialing code, for example 34. Example: `34`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SMSup API returns.

## Native endpoint

Through the native SMSup API, this operation is `POST /api/3.0/account/pricing/sms/get-prefix-pricing` (base URL `https://api.gateway360.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-prefix-pricing.md) for the provider-specific parameters and requirements.

