# SureCart: List Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SureCart `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/list-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sureCart/actions/list-orders/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `liveMode` | boolean | no | Only return live mode or test mode orders. |
| `query` | string | no | Full-text search query for the order collection. Example: `0001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkout": "string",
      "createdAt": 1,
      "fulfillmentStatus": "string",
      "id": "string",
      "liveMode": true,
      "number": "string",
      "object": "string",
      "orderType": "string",
      "pdfUrl": "https://example.com",
      "portalUrl": "https://example.com",
      "returnStatus": "string",
      "shipmentStatus": "string",
      "statementUrl": "https://example.com",
      "status": "string",
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkout` | string |  |
| `createdAt` | number |  |
| `fulfillmentStatus` | string |  |
| `id` | string |  |
| `liveMode` | boolean |  |
| `number` | string |  |
| `object` | string |  |
| `orderType` | string |  |
| `pdfUrl` | string |  |
| `portalUrl` | string |  |
| `returnStatus` | string |  |
| `shipmentStatus` | string |  |
| `statementUrl` | string |  |
| `status` | string |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native SureCart API, this operation is `GET v1/orders` (base URL `https://api.surecart.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

