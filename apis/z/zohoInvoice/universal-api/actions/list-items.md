# Zoho Invoice: List Items

Retrieves items from Zoho Invoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoInvoice/actions/list-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Invoice `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInvoice/actions/list-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoInvoice/actions/list-items/run', {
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
| `searchText` | string | no | Example: `support`. |
| `name` | string | no | Example: `Premium Support`. |
| `description` | string | no | Example: `Monthly support`. |
| `rate` | string | no | Example: `100`. |
| `taxId` | string | no | Example: `903000000012345`. |
| `filterBy` | list<string> | no | One of: `Status.Active`, `Status.All`, `Status.Inactive`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nameStartswith` | string | no | Example: `Prem`. |
| `nameContains` | string | no | Example: `Support`. |
| `descriptionStartswith` | string | no | Example: `Monthly`. |
| `descriptionContains` | string | no | Example: `support`. |
| `rateLessThan` | string | no | Example: `100`. |
| `rateLessEquals` | string | no | Example: `100`. |
| `rateGreaterThan` | string | no | Example: `100`. |
| `rateGreaterEquals` | string | no | Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "hasAttachment": true,
      "itemId": "string",
      "itemName": "Ava Chen",
      "lastModifiedTime": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "productType": "string",
      "rate": 1,
      "sku": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | date |  |
| `description` | string |  |
| `hasAttachment` | boolean |  |
| `itemId` | string |  |
| `itemName` | string |  |
| `lastModifiedTime` | date |  |
| `name` | string |  |
| `productType` | string |  |
| `rate` | number |  |
| `sku` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Zoho Invoice API, this operation is `GET /items` (base URL `https://www.zohoapis.com/invoice/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-items.md) for the provider-specific parameters and requirements.

