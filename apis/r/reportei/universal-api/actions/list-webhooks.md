# Reportei: List Webhooks

Retrieves webhooks from Reportei.

```
POST https://connect.mindcloud.co/v2/universal/apps/reportei/actions/list-webhooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reportei `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reportei/actions/list-webhooks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reportei/actions/list-webhooks/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | no | Filtrar por projeto. |
| `eventType` | string | no | Filtrar por tipo de evento. |
| `source` | string | no | Filtrar por source. |
| `status` | number | no | Filtrar por status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "event_type": "string",
          "id": 1,
          "status": 1,
          "url": "https://example.com"
        }
      ],
      "meta": {
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].event_type` | string | Webhook event type |
| `data[].id` | number | Webhook identifier |
| `data[].status` | number | Webhook status |
| `data[].url` | string | Webhook callback URL |
| `meta.total` | number | Total number of webhooks |

## Native endpoint

Through the native Reportei API, this operation is `GET /webhooks` (base URL `https://app.reportei.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-webhooks.md) for the provider-specific parameters and requirements.

