# Dubsado: List Calendar Appointments (Session Required)



```
POST https://connect.mindcloud.co/v2/universal/apps/dubsado/actions/list-calendar-appointments-session-required/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dubsado `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dubsado/actions/list-calendar-appointments-session-required/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dubsado/actions/list-calendar-appointments-session-required/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2026-05-07T12:00:00.000Z",
      "endDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | date | yes | Start date for the calendar appointment window. |
| `endDate` | date | yes | End date for the calendar appointment window. |
| `limit` | number | no | Optional result limit observed in the Dubsado app bundle for /calendar/appointment reads. |
| `job` | string | no | Optional project ID filter for /calendar/appointment reads. |
| `client` | string | no | Optional client ID filter for /calendar/appointment reads. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Dubsado API returns.

## Native endpoint

Through the native Dubsado API, this operation is `GET /calendar/appointment` (base URL `https://app.dubsado.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calendar-appointments-session-required.md) for the provider-specific parameters and requirements.

