# Meisterplan: List Calendars

Retrieves a list of calendars from Meisterplan.

```
POST https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/list-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Meisterplan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meisterplan/actions/list-calendars/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen",
      "parentId": "string",
      "path": "string",
      "workingHours": {
        "friday": 1,
        "monday": 1,
        "saturday": 1,
        "sunday": 1,
        "thursday": 1,
        "tuesday": 1,
        "wednesday": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Calendar ID |
| `name` | string | Calendar name |
| `parentId` | string | Parent calendar ID |
| `path` | string | Calendar path |
| `workingHours.friday` | number | Friday working hours |
| `workingHours.monday` | number | Monday working hours |
| `workingHours.saturday` | number | Saturday working hours |
| `workingHours.sunday` | number | Sunday working hours |
| `workingHours.thursday` | number | Thursday working hours |
| `workingHours.tuesday` | number | Tuesday working hours |
| `workingHours.wednesday` | number | Wednesday working hours |

## Native endpoint

Through the native Meisterplan API, this operation is `GET /calendars` (base URL `https://api.us.meisterplan.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calendars.md) for the provider-specific parameters and requirements.

