# VoiceGenie: Get Call Analysis or Status

Retrieves call analysis or status from VoiceGenie.

```
POST https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/get-call-analysis-or-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VoiceGenie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/get-call-analysis-or-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string",
    "customerNumber": "string",
    "action": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voiceGenie/actions/get-call-analysis-or-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string",
      "customerNumber": "string",
      "action": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | Campaign associated with the call. |
| `customerNumber` | string | yes | Customer number used in the campaign, preferably in E.164 format. |
| `action` | string | yes | Use `analysis` for transcripts or `status` for the latest call state. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native VoiceGenie API returns.

## Native endpoint

Through the native VoiceGenie API, this operation is `POST /publicRestApiActions/callAnalysisOrStatus` (base URL `https://core-saas.voicegenie.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-call-analysis-or-status.md) for the provider-specific parameters and requirements.

