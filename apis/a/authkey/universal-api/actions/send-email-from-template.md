# Authkey: Send Email From Template

Sends a templated email through Authkey.

```
POST https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-email-from-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Authkey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-email-from-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "apps@mindcloud.co",
    "mid": "1001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-email-from-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "apps@mindcloud.co",
      "mid": "1001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `email` | string | yes | Recipient email address. Example: `apps@mindcloud.co`. |
| `mid` | string | yes | Email template ID. Example: `1001`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Authkey API returns.

## Native endpoint

Through the native Authkey API, this operation is `GET https://api.authkey.io/request` (base URL `https://console.authkey.io/restapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-email-from-template.md) for the provider-specific parameters and requirements.

