# Mailform: Get All Teams



```
POST https://connect.mindcloud.co/v2/universal/apps/mailform/actions/get-all-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mailform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mailform/actions/get-all-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mailform/actions/get-all-teams/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "data": [
        {
          "balance": {},
          "id": "string",
          "joined": "2026-05-07T12:00:00.000Z",
          "name": "Ava Chen",
          "object": "string",
          "owner": true
        }
      ],
      "object": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Teams available to the authenticated user. |
| `data[].balance` | object | Prepaid account balance associated with the team. |
| `data[].id` | string | Team ID. |
| `data[].joined` | date | When the authenticated user joined the team. |
| `data[].name` | string | Team or company name. |
| `data[].object` | string | Team resource object type. |
| `data[].owner` | boolean | Whether the authenticated user is a team owner. |
| `object` | string | Envelope object type. |
| `success` | boolean | Whether the team list request succeeded. |

## Native endpoint

Through the native Mailform API, this operation is `GET /teams` (base URL `https://www.mailform.io/app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-teams.md) for the provider-specific parameters and requirements.

