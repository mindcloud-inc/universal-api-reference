# Ticketmaster: Find Suggest

Finds search suggestions in Ticketmaster by keyword and filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/find-suggest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticketmaster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/find-suggest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketmaster/actions/find-suggest/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyword": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `keyword` | string | yes | Keyword to search on. |
| `size` | number | no | Maximum number of suggestion results to return. Ticketmaster allows 1 to 5 for this endpoint. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attractions": [
        {}
      ],
      "events": [
        {}
      ],
      "venues": [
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
| `attractions` | array<object> |  |
| `events` | array<object> |  |
| `venues` | array<object> |  |

## Native endpoint

Through the native Ticketmaster API, this operation is `GET /discovery/v2/suggest.json` (base URL `https://app.ticketmaster.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-suggest.md) for the provider-specific parameters and requirements.

