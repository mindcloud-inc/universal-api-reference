# ProxiedMail: Get Received Email Details



```
POST https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/get-received-email-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProxiedMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/get-received-email-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "receivedEmailId": "81F8AD00-0000-0000-00003CC8"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/proxiedMail/actions/get-received-email-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "receivedEmailId": "81F8AD00-0000-0000-00003CC8"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `receivedEmailId` | string | yes | Example: `81F8AD00-0000-0000-00003CC8`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ProxiedMail API returns.

## Native endpoint

Through the native ProxiedMail API, this operation is `GET /received-emails/:receivedEmailId` (base URL `https://proxiedmail.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-received-email-details.md) for the provider-specific parameters and requirements.

