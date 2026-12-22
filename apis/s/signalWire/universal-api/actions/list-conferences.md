# SignalWire: List Conferences

Retrieves conferences from SignalWire.

```
POST https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-conferences/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignalWire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-conferences/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signalWire/actions/list-conferences/run', {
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
      "created_at": "2026-05-07T12:00:00.000Z",
      "current_participants": 1,
      "id": "string",
      "max_size": 1,
      "name": "Ava Chen",
      "project_id": "string",
      "region": "string",
      "status": "string",
      "type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date | Creation timestamp. |
| `current_participants` | number | Current participants in the conference. |
| `id` | string | Unique identifier for the conference. |
| `max_size` | number | Maximum size of the conference. |
| `name` | string | Name of the conference. |
| `project_id` | string | Project ID of the conference. |
| `region` | string | Region of the conference. |
| `status` | string | Status of the conference. |
| `type` | string | Type of the conference. |
| `updated_at` | date | Updated timestamp. |

## Native endpoint

Through the native SignalWire API, this operation is `GET /logs/conferences` (base URL `https://mindcloud.signalwire.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-conferences.md) for the provider-specific parameters and requirements.

