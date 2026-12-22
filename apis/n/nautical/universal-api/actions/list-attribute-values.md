# Nautical: List Attribute Values

Retrieves a list of attribute values from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-attribute-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-attribute-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-attribute-values/run', {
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
        "attributeValues": {
          "edges": [
            {
              "node": {
                "id": "string",
                "name": "Ava Chen",
                "slug": "string",
                "value": "string"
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
| `data.attributeValues.edges[].node.id` | string |  |
| `data.attributeValues.edges[].node.name` | string |  |
| `data.attributeValues.edges[].node.slug` | string |  |
| `data.attributeValues.edges[].node.value` | string |  |
| `data.attributeValues.pageInfo.endCursor` | string |  |
| `data.attributeValues.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-attribute-values.md) for the provider-specific parameters and requirements.

