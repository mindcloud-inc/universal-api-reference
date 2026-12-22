# AvoSMS: Update SMS Template

Updates an existing SMS template in AvoSMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoSMS/actions/update-sms-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AvoSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoSMS/actions/update-sms-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "modelId": "69cc2dbd29f21",
    "modelName": "MindCloud Template Updated",
    "modelContent": "MindCloud stage 3 test updated"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoSMS/actions/update-sms-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "modelId": "69cc2dbd29f21",
      "modelName": "MindCloud Template Updated",
      "modelContent": "MindCloud stage 3 test updated"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `modelId` | string | yes | SMS template ID Example: `69cc2dbd29f21`. |
| `modelName` | string | yes | SMS template name Example: `MindCloud Template Updated`. |
| `modelContent` | string | yes | SMS template content Example: `MindCloud stage 3 test updated`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native AvoSMS API returns.

## Native endpoint

Through the native AvoSMS API, this operation is `POST /v1/model/sms/update` (base URL `https://api.avosms.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-sms-template.md) for the provider-specific parameters and requirements.

