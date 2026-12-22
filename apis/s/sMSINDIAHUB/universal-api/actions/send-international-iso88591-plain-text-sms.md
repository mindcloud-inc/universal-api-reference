# SMSINDIAHUB: Send International ISO-8859-1 Plain Text SMS

Sends an international ISO-8859-1 plain text SMS in SMSINDIAHUB.

```
POST https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/send-international-iso88591-plain-text-sms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SMSINDIAHUB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/send-international-iso88591-plain-text-sms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sMSINDIAHUB/actions/send-international-iso88591-plain-text-sms/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native SMSINDIAHUB API returns.

## Native endpoint

Through the native SMSINDIAHUB API, this operation is `GET http://international.smsindiahub.in/bulksms/bulksms` (base URL `https://cloud.smsindiahub.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-international-iso88591-plain-text-sms.md) for the provider-specific parameters and requirements.

