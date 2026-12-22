# Skribble: Download Send-To Document

Retrieves the current document for a Send-To request in Skribble.

```
POST https://connect.mindcloud.co/v2/universal/apps/skribble/actions/download-send-to-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skribble `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skribble/actions/download-send-to-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accessCode": "string",
    "sendToId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skribble/actions/download-send-to-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accessCode": "string",
      "sendToId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accessCode` | string | yes | The Send-To access code. This will be sent as the X-Accesscode header. |
| `sendToId` | string | yes | The Send-To object ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Skribble API returns.

## Native endpoint

Through the native Skribble API, this operation is `GET /v2/sendto/:sendToId/download` (base URL `https://api.skribble.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/download-send-to-document.md) for the provider-specific parameters and requirements.

