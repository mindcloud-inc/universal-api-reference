# Deskpro: Get Ticket Filter

Retrieves a ticket filter from Deskpro.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-ticket-filter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deskpro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-ticket-filter/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/get-ticket-filter/run', {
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
      "id": 1,
      "isEnabled": true,
      "isGlobal": true,
      "query": "string",
      "sharedAgents": [
        1
      ],
      "sharedTeams": [
        1
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `isEnabled` | boolean |  |
| `isGlobal` | boolean |  |
| `query` | string |  |
| `sharedAgents[]` | number |  |
| `sharedTeams[]` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Deskpro API, this operation is `GET /ticket_filters/:ticketFilterId` (base URL `{{credentials.helpdeskUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket-filter.md) for the provider-specific parameters and requirements.

