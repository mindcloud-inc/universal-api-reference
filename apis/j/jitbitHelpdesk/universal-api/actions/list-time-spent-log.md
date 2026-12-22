# Jitbit Helpdesk: List Time Spent Log



```
POST https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-time-spent-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Jitbit Helpdesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-time-spent-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/jitbitHelpdesk/actions/list-time-spent-log/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ticketId` | number | yes | Jitbit ticket ID to inspect time spent log for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "string",
      "statusId": 1,
      "timeSpentInSeconds": 1,
      "userId": 1,
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | string | Log entry timestamp. |
| `statusId` | number | Ticket status ID at the time of the log entry. |
| `timeSpentInSeconds` | number | Time logged in seconds. |
| `userId` | number | Technician user ID. |
| `userName` | string | Technician username. |

## Native endpoint

Through the native Jitbit Helpdesk API, this operation is `GET /TimeSpentLog` (base URL `{{credentials.helpdeskBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-time-spent-log.md) for the provider-specific parameters and requirements.

