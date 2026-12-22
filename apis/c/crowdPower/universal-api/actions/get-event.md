# CrowdPower: Get Event

Retrieves an event from CrowdPower.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CrowdPower `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "eventId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdPower/actions/get-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "eventId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `eventId` | string | yes | Event identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "color": "string",
      "created_at": 1,
      "deleted_at": 1,
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "project_id": "string",
      "properties": [
        {}
      ],
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `color` | string |  |
| `created_at` | number |  |
| `deleted_at` | number |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `project_id` | string |  |
| `properties` | array<object> |  |
| `updated_at` | number |  |

## Native endpoint

Through the native CrowdPower API, this operation is `GET events/:event_id` (base URL `https://api.crowdpower.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-event.md) for the provider-specific parameters and requirements.

