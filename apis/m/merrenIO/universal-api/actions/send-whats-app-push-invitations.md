# MerrenIO: Send WhatsApp Push Invitations



```
POST https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/send-whats-app-push-invitations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MerrenIO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/send-whats-app-push-invitations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "680000000000000000000000",
    "recipientsPayload": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/merrenIO/actions/send-whats-app-push-invitations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "680000000000000000000000",
      "recipientsPayload": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | string | yes | Survey to send WhatsApp invitations for. Example: `680000000000000000000000`. |
| `recipientsPayload` | string | yes | Recipient data to push through Merren's WhatsApp invitation flow. Example: `[object Object]`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MerrenIO API returns.

## Native endpoint

Through the native MerrenIO API, this operation is `POST /deploy/uploadRecipent` (base URL `https://app.merren.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-whats-app-push-invitations.md) for the provider-specific parameters and requirements.

