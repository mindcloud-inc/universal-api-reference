# DivvyHQ: List Roles In Calendars



```
POST https://connect.mindcloud.co/v2/universal/apps/divvyHQ/actions/list-roles-in-calendars/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DivvyHQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/divvyHQ/actions/list-roles-in-calendars/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/divvyHQ/actions/list-roles-in-calendars/run', {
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
      "calendar": 1,
      "id": 1,
      "member": 1,
      "role": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `calendar` | number | The linked calendar id. |
| `id` | number | The role-in-calendar id. |
| `member` | number | The linked member id. |
| `role` | number | The role id. |

## Native endpoint

Through the native DivvyHQ API, this operation is `GET /roleincalendars/` (base URL `https://app.divvyhq.com/api/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-roles-in-calendars.md) for the provider-specific parameters and requirements.

