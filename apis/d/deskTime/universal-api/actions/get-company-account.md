# DeskTime: Get Company Account

Retrieves your company account details from DeskTime.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-company-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DeskTime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-company-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskTime/actions/get-company-account/run', {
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
      "__request_time": "string",
      "name": "Ava Chen",
      "timezone_identifier": "string",
      "work_duration": "string",
      "work_ends": "string",
      "work_start_tracking": "string",
      "work_starts": "string",
      "work_stop_tracking": "string",
      "working_days": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `__request_time` | string |  |
| `name` | string |  |
| `timezone_identifier` | string |  |
| `work_duration` | string |  |
| `work_ends` | string |  |
| `work_start_tracking` | string |  |
| `work_starts` | string |  |
| `work_stop_tracking` | string |  |
| `working_days` | number |  |

## Native endpoint

Through the native DeskTime API, this operation is `GET /company` (base URL `https://desktime.com/api/v2/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-company-account.md) for the provider-specific parameters and requirements.

