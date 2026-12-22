# ChargeDesk: List Agent Activity

Retrieves agent activity logs from ChargeDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/list-agent-activity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeDesk `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/list-agent-activity/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/list-agent-activity/run', {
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
      "action_params": true,
      "action_reason": "string",
      "action_type": "string",
      "company": "string",
      "context": "string",
      "description": "string",
      "event": "string",
      "ip": "string",
      "object_id": "string",
      "object_type": "string",
      "occurred": 1,
      "params": "string",
      "source": "string",
      "sub_description": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action_params` | boolean |  |
| `action_reason` | string |  |
| `action_type` | string |  |
| `company` | string |  |
| `context` | string |  |
| `description` | string |  |
| `event` | string |  |
| `ip` | string |  |
| `object_id` | string |  |
| `object_type` | string |  |
| `occurred` | number |  |
| `params` | string |  |
| `source` | string |  |
| `sub_description` | string |  |

## Native endpoint

Through the native ChargeDesk API, this operation is `GET /log/activity` (base URL `https://api.chargedesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-agent-activity.md) for the provider-specific parameters and requirements.

