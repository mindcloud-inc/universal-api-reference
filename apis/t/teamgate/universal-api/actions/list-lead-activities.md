# Teamgate: List Lead Activities

Retrieves activities for a lead in Teamgate.

```
POST https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-lead-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Teamgate `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-lead-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "leadId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/teamgate/actions/list-lead-activities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "leadId": "string"
    },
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
| `leadId` | string | yes | Lead ID whose activities should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canEdit": "string",
      "canView": "string",
      "created": {},
      "id": 1,
      "isDeleted": "string",
      "leads": [
        {}
      ],
      "owner": {},
      "recipients": [
        "string"
      ],
      "sender": "string",
      "status": "string",
      "subject": "string",
      "type": "string",
      "updated": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canEdit` | string |  |
| `canView` | string |  |
| `created` | object |  |
| `id` | number |  |
| `isDeleted` | string |  |
| `leads` | array<object> |  |
| `owner` | object |  |
| `recipients` | array<string> |  |
| `sender` | string |  |
| `status` | string |  |
| `subject` | string |  |
| `type` | string |  |
| `updated` | object |  |

## Native endpoint

Through the native Teamgate API, this operation is `GET /leads/{{leadId}}/events` (base URL `https://api.teamgate.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-lead-activities.md) for the provider-specific parameters and requirements.

