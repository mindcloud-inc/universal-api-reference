# Snapchat Conversions: Get App Signal Readiness Scores

Retrieves app signal readiness scores in Snapchat Conversions.

```
POST https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/get-app-signal-readiness-scores/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Snapchat Conversions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/get-app-signal-readiness-scores/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "snapAppId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapchatConversions/actions/get-app-signal-readiness-scores/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "snapAppId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `snapAppId` | string | yes | The Snapchat mobile app ID to retrieve event quality scores for. |
| `locale` | string | no | Optional locale code for the response. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Snapchat Conversions API returns.

## Native endpoint

Through the native Snapchat Conversions API, this operation is `GET /mobile_apps/:snapAppId/event_quality_scores` (base URL `https://adsapi.snapchat.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-signal-readiness-scores.md) for the provider-specific parameters and requirements.

