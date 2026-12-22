# Ticketmaster: List Attractions

Finds attractions in Ticketmaster by name and related filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-attractions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketmaster `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-attractions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-attractions/run', {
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
| `keyword` | string | no | Keyword to search on. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aliases": [
        "string"
      ],
      "classifications": [
        {}
      ],
      "externalLinks": {},
      "id": "string",
      "images": [
        {}
      ],
      "locale": "string",
      "name": "Ava Chen",
      "type": "string",
      "upcomingEvents": {},
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aliases` | array<string> |  |
| `classifications` | array<object> |  |
| `externalLinks` | object |  |
| `id` | string |  |
| `images` | array<object> |  |
| `locale` | string |  |
| `name` | string |  |
| `type` | string |  |
| `upcomingEvents` | object |  |
| `url` | string |  |

## Native endpoint

Through the native Ticketmaster API, this operation is `GET /discovery/v2/attractions` (base URL `https://app.ticketmaster.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-attractions.md) for the provider-specific parameters and requirements.

