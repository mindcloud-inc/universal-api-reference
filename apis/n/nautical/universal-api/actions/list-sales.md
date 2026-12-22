# Nautical: List Sales

Retrieves a list of sales from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-sales/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-sales/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-sales/run', {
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
      "data": {
        "sales": {
          "edges": [
            {
              "node": {
                "endDate": "string",
                "id": "string",
                "name": "Ava Chen",
                "startDate": "string",
                "type": "string",
                "value": 1
              }
            }
          ],
          "pageInfo": {
            "endCursor": "string",
            "hasNextPage": true
          }
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.sales.edges[].node.endDate` | string |  |
| `data.sales.edges[].node.id` | string |  |
| `data.sales.edges[].node.name` | string |  |
| `data.sales.edges[].node.startDate` | string |  |
| `data.sales.edges[].node.type` | string |  |
| `data.sales.edges[].node.value` | number |  |
| `data.sales.pageInfo.endCursor` | string |  |
| `data.sales.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales.md) for the provider-specific parameters and requirements.

