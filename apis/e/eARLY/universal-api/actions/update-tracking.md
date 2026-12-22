# EARLY: Update Tracking

Updates the current tracking session in EARLY.

```
POST https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/update-tracking/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EARLY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/update-tracking/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/update-tracking/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `note.text` | string | no | Tracking note text. |
| `activityId` | string | no | Replacement activity ID. |
| `startedAt` | string | no | Replacement tracking start timestamp in EARLY format, for example 2016-02-03T04:00:00.000. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EARLY API returns.

## Native endpoint

Through the native EARLY API, this operation is `PATCH /api/v4/tracking` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-tracking.md) for the provider-specific parameters and requirements.

