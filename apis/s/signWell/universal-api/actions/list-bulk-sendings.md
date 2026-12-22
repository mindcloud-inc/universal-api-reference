# SignWell: List Bulk Sendings

Lists bulk sends available in SignWell.

```
POST https://connect.mindcloud.co/v2/universal/apps/signWell/actions/list-bulk-sendings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SignWell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/signWell/actions/list-bulk-sendings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/signWell/actions/list-bulk-sendings/run', {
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
| `userEmail` | string | no | Email address of the user that sent the Bulk Send. |
| `limit` | number | no | Number of documents to fetch. Defaults to 10, max is 50. |
| `page` | number | no | Page number for pagination. |
| `apiApplicationId` | string | no | Unique identifier for API Application settings to use. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPage": 1,
      "nextPage": {},
      "previousPage": {},
      "totalCount": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `nextPage` | object |  |
| `previousPage` | object |  |
| `totalCount` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native SignWell API, this operation is `GET /bulk_sends` (base URL `https://www.signwell.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-bulk-sendings.md) for the provider-specific parameters and requirements.

