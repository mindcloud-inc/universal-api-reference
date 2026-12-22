# Halo Service Solutions: Get Ticket

Retrieves a ticket from Halo Service Solutions.

```
POST https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/get-ticket/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Halo Service Solutions `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/get-ticket/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/haloServiceSolutions/actions/get-ticket/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Ticket ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "agent_id": 1,
      "client_id": 1,
      "client_name": "Ava Chen",
      "datecreated": "2026-05-07T12:00:00.000Z",
      "details": "string",
      "id": 1,
      "is_project": true,
      "reference": "string",
      "site_id": 1,
      "site_name": "Ava Chen",
      "status_id": 1,
      "summary": "string",
      "team": "string",
      "team_id": 1,
      "tickettype_id": 1,
      "user_id": 1,
      "user_name": "Ava Chen",
      "workflow_id": 1,
      "workflow_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `agent_id` | number |  |
| `client_id` | number |  |
| `client_name` | string |  |
| `datecreated` | date |  |
| `details` | string |  |
| `id` | number |  |
| `is_project` | boolean |  |
| `reference` | string |  |
| `site_id` | number |  |
| `site_name` | string |  |
| `status_id` | number |  |
| `summary` | string |  |
| `team` | string |  |
| `team_id` | number |  |
| `tickettype_id` | number |  |
| `user_id` | number |  |
| `user_name` | string |  |
| `workflow_id` | number |  |
| `workflow_name` | string |  |

## Native endpoint

Through the native Halo Service Solutions API, this operation is `GET /Tickets/:id` (base URL `https://mindcloud.halopsa.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-ticket.md) for the provider-specific parameters and requirements.

