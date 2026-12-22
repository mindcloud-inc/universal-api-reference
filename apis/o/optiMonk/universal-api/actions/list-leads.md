# OptiMonk: List Leads

Retrieves leads from OptiMonk.

```
POST https://connect.mindcloud.co/v2/universal/apps/optiMonk/actions/list-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OptiMonk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optiMonk/actions/list-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optiMonk/actions/list-leads/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `interval` | string | no | Predefined reporting interval. |
| `from` | string | no | Start date or datetime for a custom interval. |
| `to` | string | no | End date or datetime for a custom interval. |
| `page` | number | no | Pagination index. Starts at 1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign": {},
      "createdAt": "string",
      "customFields": {},
      "email": "ava@example.com",
      "errors": [
        {}
      ],
      "firstName": "Ava",
      "lastName": "Chen",
      "phone": "string",
      "syncStatus": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign` | object |  |
| `createdAt` | string |  |
| `customFields` | object |  |
| `email` | string |  |
| `errors` | array<object> |  |
| `firstName` | string |  |
| `lastName` | string |  |
| `phone` | string |  |
| `syncStatus` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native OptiMonk API, this operation is `GET /leads/` (base URL `https://api.optimonk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-leads.md) for the provider-specific parameters and requirements.

