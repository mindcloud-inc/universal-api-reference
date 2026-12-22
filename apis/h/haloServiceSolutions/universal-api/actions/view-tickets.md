# Halo Service Solutions: View Tickets

Retrieves tickets from a Halo Service Solutions ticket view.

```
POST https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/view-tickets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Halo Service Solutions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/view-tickets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "[]": [
      {}
    ],
    "[].id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/view-tickets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "[]": [{}],
      "[].id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `[]` | array<object> | yes | Array of ticket objects to view. |
| `[].id` | number | yes | Ticket ID inside the request array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_open_search_score": 1,
      "changeseq": 1,
      "id": 1,
      "lastincomingemail": "2026-05-07T12:00:00.000Z",
      "table": 1,
      "use": "string",
      "viewers": [
        {}
      ],
      "visible_child_tickets": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_open_search_score` | number |  |
| `changeseq` | number |  |
| `id` | number |  |
| `lastincomingemail` | date |  |
| `table` | number |  |
| `use` | string |  |
| `viewers` | array<object> |  |
| `visible_child_tickets` | number |  |

## Native endpoint

Through the native Halo Service Solutions API, this operation is `POST /Tickets/View` (base URL `https://mindcloud.halopsa.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-tickets.md) for the provider-specific parameters and requirements.

