# Invoice Ninja: List Vendors



```
POST https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/list-vendors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Invoice Ninja `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/list-vendors/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoiceNinja/actions/list-vendors/run', {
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
      "archivedAt": 1,
      "contacts": [
        {}
      ],
      "countryId": "string",
      "createdAt": 1,
      "currencyId": "string",
      "displayName": "Ava Chen",
      "documents": [
        {}
      ],
      "id": "string",
      "isDeleted": true,
      "name": "Ava Chen",
      "number": "string",
      "phone": "string",
      "privateNotes": "string",
      "publicNotes": "string",
      "updatedAt": 1,
      "website": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archivedAt` | number |  |
| `contacts` | array<object> |  |
| `countryId` | string |  |
| `createdAt` | number |  |
| `currencyId` | string |  |
| `displayName` | string |  |
| `documents` | array<object> |  |
| `id` | string |  |
| `isDeleted` | boolean |  |
| `name` | string |  |
| `number` | string |  |
| `phone` | string |  |
| `privateNotes` | string |  |
| `publicNotes` | string |  |
| `updatedAt` | number |  |
| `website` | string |  |

## Native endpoint

Through the native Invoice Ninja API, this operation is `GET /vendors` (base URL `https://invoicing.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-vendors.md) for the provider-specific parameters and requirements.

