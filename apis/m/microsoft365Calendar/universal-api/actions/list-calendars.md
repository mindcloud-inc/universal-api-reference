# Microsoft 365 Calendar: List Calendars

Retrieves calendars from Microsoft 365 Calendar.

```
POST https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/list-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft 365 Calendar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/list-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoft365Calendar/actions/list-calendars/run', {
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
      "canEdit": true,
      "canShare": true,
      "color": "string",
      "id": "string",
      "isDefaultCalendar": true,
      "isRemovable": true,
      "name": "Ava Chen",
      "owner": {
        "address": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canEdit` | boolean | Whether the signed-in user can edit the calendar. |
| `canShare` | boolean | Whether the signed-in user can share the calendar. |
| `color` | string | Calendar color. |
| `id` | string | Calendar ID. |
| `isDefaultCalendar` | boolean | Whether this is the default calendar. |
| `isRemovable` | boolean | Whether the calendar can be removed. |
| `name` | string | Calendar display name. |
| `owner.address` | string | Calendar owner email address. |
| `owner.name` | string | Calendar owner display name. |

## Native endpoint

Through the native Microsoft 365 Calendar API, this operation is `GET /v1.0/me/calendars` (base URL `https://graph.microsoft.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calendars.md) for the provider-specific parameters and requirements.

