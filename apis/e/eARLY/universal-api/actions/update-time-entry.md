# EARLY: Update Time Entry

Updates a time entry in EARLY.

```
POST https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/update-time-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EARLY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/update-time-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "timeEntryId": "string",
    "activityId": "string",
    "startedAt": "string",
    "stoppedAt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eARLY/actions/update-time-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "timeEntryId": "string",
      "activityId": "string",
      "startedAt": "string",
      "stoppedAt": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `timeEntryId` | string | yes | Time entry ID. |
| `activityId` | string | yes | Activity ID. |
| `startedAt` | string | yes | Updated start timestamp in EARLY format, for example 2016-08-05T06:01:00.000. |
| `stoppedAt` | string | yes | Updated stop timestamp in EARLY format, for example 2016-08-05T07:01:00.000. |
| `note.text` | string | no | Updated note text. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EARLY API returns.

## Native endpoint

Through the native EARLY API, this operation is `PATCH /api/v4/time-entries/:timeEntryId` (base URL `https://api.early.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-time-entry.md) for the provider-specific parameters and requirements.

