# Nautical: List Avalara Request Logs

Retrieves a list of Avalara request logs from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-avalara-request-logs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-avalara-request-logs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-avalara-request-logs/run', {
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
        "avalaraRequestLogs": {
          "edges": [
            {
              "node": {
                "createdAt": "string",
                "error": "string",
                "id": "string",
                "requestUrl": "https://example.com"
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
| `data.avalaraRequestLogs.edges[].node.createdAt` | string |  |
| `data.avalaraRequestLogs.edges[].node.error` | string |  |
| `data.avalaraRequestLogs.edges[].node.id` | string |  |
| `data.avalaraRequestLogs.edges[].node.requestUrl` | string |  |
| `data.avalaraRequestLogs.pageInfo.endCursor` | string |  |
| `data.avalaraRequestLogs.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-avalara-request-logs.md) for the provider-specific parameters and requirements.

