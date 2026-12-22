# GIRITON: Delete Attendance Event

Deletes an attendance event from GIRITON.

```
POST https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/delete-attendance-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GIRITON `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/delete-attendance-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "attendanceEventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gIRITON/actions/delete-attendance-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "attendanceEventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `attendanceEventId` | string | yes | Attendance event ID to delete. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native GIRITON API returns.

## Native endpoint

Through the native GIRITON API, this operation is `DELETE /attendance/attendanceEvent` (base URL `https://rest.giriton.com/system/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-attendance-event.md) for the provider-specific parameters and requirements.

