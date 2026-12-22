# Deskpro: List Ticket Filters

Retrieves a list of ticket filters from Deskpro.

```
POST https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/list-ticket-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deskpro `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/list-ticket-filters/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deskpro/actions/list-ticket-filters/run', {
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

Through the native Deskpro API, this operation is `GET /ticket_filters` (base URL `{{credentials.helpdeskUrl}}/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-ticket-filters.md) for the provider-specific parameters and requirements.

