# eTermin: List Calendar Absences

Retrieves calendar absences from eTermin.

```
POST https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-calendar-absences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eTermin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-calendar-absences/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eTermin/actions/list-calendar-absences/run', {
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
| `calendarid` | number | yes | ID of the calendar. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dynamicdays": 1,
      "enddate": "string",
      "id": 1,
      "nwtype": 1,
      "reason": "string",
      "startdate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dynamicdays` | number |  |
| `enddate` | string |  |
| `id` | number |  |
| `nwtype` | number |  |
| `reason` | string |  |
| `startdate` | string |  |

## Native endpoint

Through the native eTermin API, this operation is `GET /api/calendarsnonworkingtimes` (base URL `https://www.etermin.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calendar-absences.md) for the provider-specific parameters and requirements.

