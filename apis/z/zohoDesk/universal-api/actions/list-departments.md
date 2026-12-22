# Zoho Desk: List Departments



```
POST https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-departments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Desk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-departments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoDesk/actions/list-departments/run', {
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
      "createdTime": "2026-05-07T12:00:00.000Z",
      "creatorId": "string",
      "description": "string",
      "id": "string",
      "isAssignToTeamEnabled": true,
      "isDefault": true,
      "isEnabled": true,
      "isVisibleInCustomerPortal": true,
      "name": "Ava Chen",
      "nameInCustomerPortal": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | date |  |
| `creatorId` | string |  |
| `description` | string |  |
| `id` | string |  |
| `isAssignToTeamEnabled` | boolean |  |
| `isDefault` | boolean |  |
| `isEnabled` | boolean |  |
| `isVisibleInCustomerPortal` | boolean |  |
| `name` | string |  |
| `nameInCustomerPortal` | string |  |

## Native endpoint

Through the native Zoho Desk API, this operation is `GET /departments` (base URL `https://desk.zoho.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-departments.md) for the provider-specific parameters and requirements.

