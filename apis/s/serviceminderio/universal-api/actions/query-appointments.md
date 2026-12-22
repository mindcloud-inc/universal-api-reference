# serviceminder.io: Query Appointments

Finds appointments in ServiceMinder by date, contact, or agent.

```
POST https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/query-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a serviceminder.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/query-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serviceminderio/actions/query-appointments/run', {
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
| `fromDate` | date | no | Start date for appointment query. |
| `throughDate` | date | no | End date for appointment query. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | number | no | Filter by contact identifier. |
| `serviceAgentId` | number | no | Filter by service agent identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appointments": [
        {}
      ],
      "count": 1,
      "message": "string",
      "resultCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointments` | array<object> |  |
| `count` | number |  |
| `message` | string |  |
| `resultCode` | number |  |

## Native endpoint

Through the native serviceminder.io API, this operation is `POST /appointments/query` (base URL `https://serviceminder.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-appointments.md) for the provider-specific parameters and requirements.

