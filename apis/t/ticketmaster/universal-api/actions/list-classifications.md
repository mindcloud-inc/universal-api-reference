# Ticketmaster: List Classifications

Finds classifications in Ticketmaster by name and related filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-classifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketmaster `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-classifications/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/list-classifications/run', {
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
      "family": true,
      "genre": {
        "id": "string",
        "name": "Ava Chen"
      },
      "segment": {
        "id": "string",
        "name": "Ava Chen"
      },
      "type": {
        "id": "string",
        "name": "Ava Chen"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `family` | boolean |  |
| `genre` | object |  |
| `genre.id` | string |  |
| `genre.name` | string |  |
| `segment` | object |  |
| `segment.id` | string |  |
| `segment.name` | string |  |
| `type` | object |  |
| `type.id` | string |  |
| `type.name` | string |  |

## Native endpoint

Through the native Ticketmaster API, this operation is `GET /discovery/v2/classifications` (base URL `https://app.ticketmaster.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-classifications.md) for the provider-specific parameters and requirements.

