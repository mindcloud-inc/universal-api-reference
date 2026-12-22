# Date & Time: List Date & Time + iOS Reminders Applets



```
POST https://connect.mindcloud.co/v2/universal/apps/dateTime/actions/list-date-time-ios-reminders-applets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Date & Time `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dateTime/actions/list-date-time-ios-reminders-applets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dateTime/actions/list-date-time-ios-reminders-applets/run', {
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
| `limit` | number | no | Maximum number of applets to return. Default: `10`. |
| `offset` | number | no | Number of applets to skip before returning results. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applets_from_two_channels": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applets_from_two_channels` | array<object> | List Date & Time + iOS Reminders Applets response root. |

## Native endpoint

Through the native Date & Time API, this operation is `POST api/v3/graph` (base URL `https://ifttt.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-date-time-ios-reminders-applets.md) for the provider-specific parameters and requirements.

