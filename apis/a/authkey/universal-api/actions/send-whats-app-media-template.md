# Authkey: Send WhatsApp Media Template

Sends a WhatsApp media template through Authkey.

```
POST https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-whats-app-media-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Authkey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-whats-app-media-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/authkey/actions/send-whats-app-media-template/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `countryCode` | string | no | Recipient country dialing code. |
| `headerData` | string | no | Public file URL for the media header. |
| `headerFileName` | string | no | Header file name. |
| `mobile` | string | no | Recipient mobile number. |
| `wid` | string | no | WhatsApp template ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Authkey API returns.

## Native endpoint

Through the native Authkey API, this operation is `GET https://console.authkey.io/restapi/request.php` (base URL `https://console.authkey.io/restapi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-whats-app-media-template.md) for the provider-specific parameters and requirements.

