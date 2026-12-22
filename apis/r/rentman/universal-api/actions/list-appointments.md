# Rentman: List Appointments



```
POST https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-appointments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rentman `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-appointments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rentman/actions/list-appointments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "creator": "string",
      "displayname": "Ava Chen",
      "end": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "is_plannable": true,
      "is_public": true,
      "location": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "recurrence_enddate": "2026-05-07T12:00:00.000Z",
      "recurrence_group": 1,
      "recurrence_interval": 1,
      "recurrence_interval_unit": "string",
      "recurrence_weekdays": "string",
      "remark": "string",
      "start": "2026-05-07T12:00:00.000Z",
      "synchronisation_uri": "string",
      "synchronization_id": "string",
      "updateHash": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `created` | date |  |
| `creator` | string |  |
| `displayname` | string |  |
| `end` | date |  |
| `id` | number |  |
| `is_plannable` | boolean |  |
| `is_public` | boolean |  |
| `location` | string |  |
| `modified` | date |  |
| `name` | string |  |
| `recurrence_enddate` | date |  |
| `recurrence_group` | number |  |
| `recurrence_interval` | number |  |
| `recurrence_interval_unit` | string |  |
| `recurrence_weekdays` | string |  |
| `remark` | string |  |
| `start` | date |  |
| `synchronisation_uri` | string |  |
| `synchronization_id` | string |  |
| `updateHash` | string |  |

## Native endpoint

Through the native Rentman API, this operation is `GET /appointments` (base URL `https://api.rentman.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-appointments.md) for the provider-specific parameters and requirements.

