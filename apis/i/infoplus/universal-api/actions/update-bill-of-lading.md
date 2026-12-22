# Infoplus: Update Bill of Lading

Updates an existing bill of lading in Infoplus.

```
POST https://connect.mindcloud.co/v2/universal/apps/infoplus/actions/update-bill-of-lading/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Infoplus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/infoplus/actions/update-bill-of-lading/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/infoplus/actions/update-bill-of-lading/run', {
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
      "bolDate": "2026-05-07T12:00:00.000Z",
      "bolNo": "string",
      "carrierName": "Ava Chen",
      "createDate": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "modifyDate": "2026-05-07T12:00:00.000Z",
      "orderNo": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bolDate` | date |  |
| `bolNo` | string |  |
| `carrierName` | string |  |
| `createDate` | date |  |
| `id` | number |  |
| `modifyDate` | date |  |
| `orderNo` | number |  |

## Native endpoint

Through the native Infoplus API, this operation is `PUT /billOfLading` (base URL `https://luxomo.infopluswms.com/infoplus-wms/api/v3.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-bill-of-lading.md) for the provider-specific parameters and requirements.

