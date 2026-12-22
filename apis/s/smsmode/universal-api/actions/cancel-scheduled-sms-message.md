# smsmode: Cancel Scheduled SMS Message



```
POST https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/cancel-scheduled-sms-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a smsmode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/cancel-scheduled-sms-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "campaignId": "string",
    "messageId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smsmode/actions/cancel-scheduled-sms-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "campaignId": "string",
      "messageId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Channel ID path parameter from the smsmode API route. |
| `campaignId` | string | yes | Campaign ID path parameter from the smsmode API route. |
| `messageId` | string | yes | Message ID path parameter from the smsmode API route. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native smsmode API returns.

## Native endpoint

Through the native smsmode API, this operation is `DELETE sms/v1/channels/:channelId/campaigns/:campaignId/messages/:messageId` (base URL `https://rest.smsmode.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-scheduled-sms-message.md) for the provider-specific parameters and requirements.

