# ZAP POST: List Active Submissions For Campaign

Retrieves active submissions for a specific campaign from ZAP POST.

```
POST https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/list-active-submissions-for-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZAP POST `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/list-active-submissions-for-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zAPPOST/actions/list-active-submissions-for-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | The campaign UUID to list active submissions for. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ZAP POST API returns.

## Native endpoint

Through the native ZAP POST API, this operation is `GET /api/v1/submissions/Active/:campaignId` (base URL `https://api.zappost.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-submissions-for-campaign.md) for the provider-specific parameters and requirements.

