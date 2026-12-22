# ZAP POST: Create Single Record Submission For Specific Scheduled Send

Creates a single-record submission for a specific scheduled send.

```
POST https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/create-single-record-submission-for-specific-scheduled-send/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZAP POST `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/create-single-record-submission-for-specific-scheduled-send/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string",
    "scheduledSendDateId": "string",
    "submissions[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/create-single-record-submission-for-specific-scheduled-send/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string",
      "scheduledSendDateId": "string",
      "submissions[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | The campaign UUID to submit the record against. |
| `scheduledSendDateId` | string | yes | The specific scheduled send UUID to use. |
| `submissions[]` | array<object> | yes | Provide a single submission record in the array for the /records endpoint. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ZAP POST API returns.

## Native endpoint

Through the native ZAP POST API, this operation is `POST /api/v1/records` (base URL `https://api.zappost.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-single-record-submission-for-specific-scheduled-send.md) for the provider-specific parameters and requirements.

