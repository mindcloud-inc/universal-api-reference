# vionvi CRM: List Leads

Retrieves leads from vionvi CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/vionviCRM/actions/list-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a vionvi CRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vionviCRM/actions/list-leads/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vionviCRM/actions/list-leads/run', {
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
      "clientId": 1,
      "dtCreate": 1,
      "dtUpdate": 1,
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen",
      "phone": "string",
      "sourceId": 1,
      "statusId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientId` | number |  |
| `dtCreate` | number |  |
| `dtUpdate` | number |  |
| `email` | string |  |
| `id` | number |  |
| `name` | string |  |
| `phone` | string |  |
| `sourceId` | number |  |
| `statusId` | number |  |

## Native endpoint

Through the native vionvi CRM API, this operation is `GET /lead` (base URL `https://280-crm-api.vionvi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-leads.md) for the provider-specific parameters and requirements.

