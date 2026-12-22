# GrassBlade LRS: List State IDs Since

Retrieves state document IDs from GrassBlade LRS since a timestamp.

```
POST https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/list-state-ids-since/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrassBlade LRS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/list-state-ids-since/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "activityId": "https://mindcloud.dev/grassblade/activity/stage3-20260406",
    "agent": "[object Object]",
    "since": "2026-04-06T18:05:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grassBladeLRS/actions/list-state-ids-since/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "activityId": "https://mindcloud.dev/grassblade/activity/stage3-20260406",
      "agent": "[object Object]",
      "since": "2026-04-06T18:05:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `activityId` | string | yes | Example: `https://mindcloud.dev/grassblade/activity/stage3-20260406`. |
| `agent` | string | yes | Example: `[object Object]`. |
| `since` | string | yes | Example: `2026-04-06T18:05:00Z`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GrassBlade LRS API returns.

## Native endpoint

Through the native GrassBlade LRS API, this operation is `GET /activities/state` (base URL `https://test.gblrs.com/xAPI`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-state-ids-since.md) for the provider-specific parameters and requirements.

