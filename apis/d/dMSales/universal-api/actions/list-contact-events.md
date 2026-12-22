# DMSales: List Contact Events

Retrieves contact events from DMSales.

```
POST https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/list-contact-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DMSales `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/list-contact-events/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "baseKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dMSales/actions/list-contact-events/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "baseKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `baseKey` | string | yes | Contact base key. |
| `dateFrom` | date | no | Start date for event filtering (YYYY-MM-DD). |
| `dateTo` | date | no | End date for event filtering (YYYY-MM-DD). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "events": [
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
| `events` | array<object> |  |
| `total` | number |  |

## Native endpoint

Through the native DMSales API, this operation is `GET /api/contact-card/events` (base URL `https://app.dmsales.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-contact-events.md) for the provider-specific parameters and requirements.

