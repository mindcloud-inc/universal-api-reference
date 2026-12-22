# Hiboutik: Get First Closed Sale

Retrieves the first closed sale for a store in Hiboutik.

```
POST https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/get-first-closed-sale/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hiboutik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/get-first-closed-sale/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/get-first-closed-sale/run', {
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
| `storeId` | string | no | The Hiboutik store id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "customersId": 1,
      "saleId": 1,
      "total": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `customersId` | number |  |
| `saleId` | number |  |
| `total` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Hiboutik API, this operation is `GET /first_closed_sale/:store_id` (base URL `https://mindcloudhiboutik20260402.hiboutik.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-first-closed-sale.md) for the provider-specific parameters and requirements.

