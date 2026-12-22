# eTermin: List Working Times

Retrieves working times from eTermin.

```
POST https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-working-times/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eTermin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-working-times/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calendarid": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-working-times/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "calendarid": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `calendarid` | number | yes | CalendarID of the calendar you need the working times for |
| `all` | boolean | no | Use this parameter instead of calendarid, if you want the workingtimes of all calendars |
| `join` | number | no | Set to 1 for the same information but with names instead of numbers |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allServiceIDsRequired": 1,
      "calendarIntervalId": 1,
      "enabled": true,
      "endTime": "string",
      "id": 1,
      "locationId": 1,
      "serviceIDs": "string",
      "slotType": 1,
      "startTime": "string",
      "validWithServiceId": 1,
      "weekDay": "string",
      "weekDayIdx": 1,
      "weekType": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allServiceIDsRequired` | number |  |
| `calendarIntervalId` | number |  |
| `enabled` | boolean |  |
| `endTime` | string |  |
| `id` | number |  |
| `locationId` | number |  |
| `serviceIDs` | string |  |
| `slotType` | number |  |
| `startTime` | string |  |
| `validWithServiceId` | number |  |
| `weekDay` | string |  |
| `weekDayIdx` | number |  |
| `weekType` | number |  |

## Native endpoint

Through the native eTermin API, this operation is `GET /api/workingtimes` (base URL `https://www.etermin.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-working-times.md) for the provider-specific parameters and requirements.

