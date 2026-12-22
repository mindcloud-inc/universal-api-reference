# Leadspicker: List Dashboard Timeline Events

Retrieves dashboard timeline events from Leadspicker.

```
POST https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-dashboard-timeline-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leadspicker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-dashboard-timeline-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadspicker/actions/list-dashboard-timeline-events/run', {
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
| `page` | number | no | Dashboard logs page number. Default: `1`. |
| `pageSize` | number | no | Dashboard logs page size. Default: `50`. |
| `search` | string | no | Search dashboard logs. |
| `eventTypes` | string<string> | no | Comma-separated event types to include. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "page": 1,
      "page_size": 1,
      "results": [
        {}
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `page` | number |  |
| `page_size` | number |  |
| `results` | array<object> |  |
| `total` | number |  |

## Native endpoint

Through the native Leadspicker API, this operation is `GET /app/sb/api/dashboard/logs` (base URL `https://app.leadspicker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dashboard-timeline-events.md) for the provider-specific parameters and requirements.

