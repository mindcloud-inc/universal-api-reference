# Infoplus: Update Warehouse

Updates an existing warehouse in Infoplus.

```
POST https://connect.mindcloud.co/v2/universal/apps/infoplus/actions/update-warehouse/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infoplus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infoplus/actions/update-warehouse/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infoplus/actions/update-warehouse/run', {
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
      "city": "string",
      "company": "string",
      "createDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "modifyDate": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `city` | string | Warehouse city. |
| `company` | string | Warehouse company. |
| `createDate` | date | Warehouse creation timestamp. |
| `id` | number | Warehouse ID. |
| `modifyDate` | date | Warehouse modification timestamp. |
| `name` | string | Warehouse name. |

## Native endpoint

Through the native Infoplus API, this operation is `PUT /warehouse` (base URL `https://luxomo.infopluswms.com/infoplus-wms/api/v3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-warehouse.md) for the provider-specific parameters and requirements.

