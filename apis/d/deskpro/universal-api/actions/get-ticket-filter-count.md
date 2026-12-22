# Deskpro: Get Ticket Filter Count

Retrieves the ticket count for a Deskpro filter.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-ticket-filter-count/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deskpro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-ticket-filter-count/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ticketFilterId": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-ticket-filter-count/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ticketFilterId": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ticketFilterId` | number | yes | Example: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "groupedBy": "string",
      "id": 1,
      "title": "string",
      "type": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `groupedBy` | string |  |
| `id` | number |  |
| `title` | string |  |
| `type` | string |  |
| `value` | string |  |

## Native endpoint

Through the native Deskpro API, this operation is `GET /ticket_filters/:ticketFilterId/count` (base URL `{{credentials.helpdeskUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket-filter-count.md) for the provider-specific parameters and requirements.

