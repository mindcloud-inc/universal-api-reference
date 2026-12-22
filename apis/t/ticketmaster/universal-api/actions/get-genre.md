# Ticketmaster: Get Genre

Retrieves details for a specific genre from Ticketmaster.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-genre/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketmaster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-genre/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/get-genre/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The unique identifier for the genre. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "locale": "string",
      "name": "Ava Chen",
      "subgenres": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `locale` | string |  |
| `name` | string |  |
| `subgenres` | array<object> |  |

## Native endpoint

Through the native Ticketmaster API, this operation is `GET /discovery/v2/classifications/genres/:id` (base URL `https://app.ticketmaster.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-genre.md) for the provider-specific parameters and requirements.

