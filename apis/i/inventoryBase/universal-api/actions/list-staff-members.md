# InventoryBase: List Staff Members

Retrieves all staff members from InventoryBase.

```
POST https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/list-staff-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InventoryBase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/list-staff-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inventoryBase/actions/list-staff-members/run', {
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
          "address": {
            "city": "string",
            "line1": "string",
            "postcode": "string"
          },
          "availabilityLocation": {},
          "company": "string",
          "customFields": {},
          "email": "ava@example.com",
          "id": 1,
          "lastLogin": "string",
          "loginEnabled": true,
          "name": "Ava Chen",
          "settings": {},
          "telephone": "string",
          "twoFactorEnabled": true
        }
      ],
      "links": {
        "first": "https://example.com",
        "last": "https://example.com",
        "next": "https://example.com",
        "prev": "https://example.com",
        "self": "https://example.com"
      },
      "pagination": {
        "currentPage": 1,
        "perPage": 1,
        "totalPages": 1,
        "totalRecords": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data[].address` | object |  |
| `data[].address.city` | string |  |
| `data[].address.line1` | string |  |
| `data[].address.postcode` | string |  |
| `data[].availabilityLocation` | object |  |
| `data[].company` | string |  |
| `data[].customFields` | object |  |
| `data[].email` | string |  |
| `data[].id` | number |  |
| `data[].lastLogin` | string |  |
| `data[].loginEnabled` | boolean |  |
| `data[].name` | string |  |
| `data[].settings` | object |  |
| `data[].telephone` | string |  |
| `data[].twoFactorEnabled` | boolean |  |
| `links` | object |  |
| `links.first` | string |  |
| `links.last` | string |  |
| `links.next` | string |  |
| `links.prev` | string |  |
| `links.self` | string |  |
| `pagination` | object |  |
| `pagination.currentPage` | number |  |
| `pagination.perPage` | number |  |
| `pagination.totalPages` | number |  |
| `pagination.totalRecords` | number |  |

## Native endpoint

Through the native InventoryBase API, this operation is `GET /staff` (base URL `https://api.inventorybase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-staff-members.md) for the provider-specific parameters and requirements.

