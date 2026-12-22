# Nautical: List Import Files

Retrieves a list of import files from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-import-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-import-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-import-files/run', {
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
        "importFiles": {
          "edges": [
            {
              "node": {
                "createdAt": "string",
                "id": "string",
                "status": "string",
                "updatedAt": "string",
                "url": "https://example.com"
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
| `data.importFiles.edges[].node.createdAt` | string |  |
| `data.importFiles.edges[].node.id` | string |  |
| `data.importFiles.edges[].node.status` | string |  |
| `data.importFiles.edges[].node.updatedAt` | string |  |
| `data.importFiles.edges[].node.url` | string |  |
| `data.importFiles.pageInfo.endCursor` | string |  |
| `data.importFiles.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-import-files.md) for the provider-specific parameters and requirements.

