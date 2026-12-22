# ChargeBee: Retrieve Event

Retrieves an event from ChargeBee.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-event/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeBee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-event/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "event_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/retrieve-event/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "event_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `event_id` | string | yes | The Chargebee event identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "api_version": "string",
      "content": {},
      "event_type": "string",
      "id": "string",
      "object": "string",
      "occurred_at": 1,
      "source": "string",
      "webhook_status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_version` | string |  |
| `content` | object |  |
| `event_type` | string |  |
| `id` | string |  |
| `object` | string |  |
| `occurred_at` | number |  |
| `source` | string |  |
| `webhook_status` | string |  |

## Native endpoint

Through the native ChargeBee API, this operation is `GET events/:event_id` (base URL `https://{{credentials.baseUrl}}.chargebee.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-event.md) for the provider-specific parameters and requirements.

