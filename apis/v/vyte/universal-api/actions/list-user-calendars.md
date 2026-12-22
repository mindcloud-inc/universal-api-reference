# Vyte: List User Calendars

Retrieves a user's calendars from Vyte.

```
POST https://connect.mindcloud.co/v2/universal/apps/vyte/actions/list-user-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vyte `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vyte/actions/list-user-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vyte/actions/list-user-calendars/run', {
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
| `userId` | string | no | The Vyte user ID. Default: `69ca9fead310017cb903a0fd`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "belongs_to": "string",
      "calendars": [
        {}
      ],
      "default_calendar": {},
      "sync_suggestions": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `belongs_to` | string |  |
| `calendars` | array<object> |  |
| `default_calendar` | object |  |
| `sync_suggestions` | boolean |  |

## Native endpoint

Through the native Vyte API, this operation is `GET v2/users/:user_id/calendars` (base URL `https://api.vyte.in`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-calendars.md) for the provider-specific parameters and requirements.

