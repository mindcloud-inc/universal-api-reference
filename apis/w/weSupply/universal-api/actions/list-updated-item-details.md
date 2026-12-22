# WeSupply: List Updated Item Details

Retrieves updated item details from WeSupply.

```
POST https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/list-updated-item-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeSupply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/list-updated-item-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weSupply/actions/list-updated-item-details/run', {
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
| `endDate` | string | no | Inclusive end date for the item update listing window. |
| `itemStatusId` | string | no | Optional item status filter for the listing. |
| `page` | string | no | Page number for paginated item updates. |
| `sort` | string | no | Sort order for the returned item updates. |
| `startDate` | string | no | Inclusive start date for the item update listing window. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Items": "string",
      "LastUpdated": "string",
      "OrderExternalOrderID": "string",
      "OrderID": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Items` | string |  |
| `LastUpdated` | string |  |
| `OrderExternalOrderID` | string |  |
| `OrderID` | string |  |

## Native endpoint

Through the native WeSupply API, this operation is `GET /external/item-update` (base URL `https://{{credentials.subdomain}}.labs.wesupply.xyz/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-updated-item-details.md) for the provider-specific parameters and requirements.

