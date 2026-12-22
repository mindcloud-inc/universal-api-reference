# Booqable: List Stock Items

Retrieves stock item records from Booqable.

```
POST https://connect.mindcloud.co/v2/universal/apps/booqable/actions/list-stock-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Booqable `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/booqable/actions/list-stock-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/booqable/actions/list-stock-items/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | string | no | Booqable filters as a JSON object, for example {"archived":{"eq":false}}. |
| `include` | string | no | Comma-separated relationships to sideload, for example product,barcode,location. Example: `product,barcode,location`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "archived": true,
        "createdAt": "2026-05-07T12:00:00.000Z",
        "identifier": "string",
        "status": "string",
        "stockItemType": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      },
      "id": "string",
      "relationships": {},
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.archived` | boolean | Whether the stock item is archived. |
| `attributes.createdAt` | date | When the stock item was created. |
| `attributes.identifier` | string | Stock item identifier. |
| `attributes.status` | string | Current stock item status. |
| `attributes.stockItemType` | string | Stock item type. |
| `attributes.updatedAt` | date | When the stock item was last updated. |
| `id` | string | Stock item ID. |
| `relationships` | object | Stock item relationships. |
| `type` | string | Resource type. |

## Native endpoint

Through the native Booqable API, this operation is `GET /stock_items` (base URL `https://{{credentials.companySlug}}.booqable.com/api/4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-stock-items.md) for the provider-specific parameters and requirements.

