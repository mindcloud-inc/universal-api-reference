# AddEvent: List timezones



```
POST https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/list-timezones/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AddEvent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/list-timezones/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/addEvent/actions/list-timezones/run', {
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
      "isDst": true,
      "localTime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "tzidAbbr": "string",
      "utcOffset": 1,
      "utcOffsetHours": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isDst` | boolean |  |
| `localTime` | date |  |
| `name` | string | Timezone identifier. |
| `tzidAbbr` | string |  |
| `utcOffset` | number |  |
| `utcOffsetHours` | string |  |

## Native endpoint

Through the native AddEvent API, this operation is `GET /timezones` (base URL `https://api.addevent.com/calevent/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-timezones.md) for the provider-specific parameters and requirements.

