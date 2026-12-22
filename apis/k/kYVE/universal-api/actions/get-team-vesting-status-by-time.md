# KYVE: Get Team Vesting Status By Time



```
POST https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-team-vesting-status-by-time/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KYVE `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-team-vesting-status-by-time/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "time": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kYVE/actions/get-team-vesting-status-by-time/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "time": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Team vesting account ID. |
| `time` | string | yes | Unix timestamp to calculate vesting progress at. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "plan": {},
      "request_date": "string",
      "status": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `plan` | object |  |
| `request_date` | string |  |
| `status` | object |  |

## Native endpoint

Through the native KYVE API, this operation is `GET /kyve/team/v1beta1/team_vesting_status_by_time/{id}/{time}` (base URL `https://api.kyve.network`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-team-vesting-status-by-time.md) for the provider-specific parameters and requirements.

