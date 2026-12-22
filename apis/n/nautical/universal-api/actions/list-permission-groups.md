# Nautical: List Permission Groups

Retrieves a list of permission groups from Nautical.

```
POST https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-permission-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nautical `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-permission-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nautical/actions/list-permission-groups/run', {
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
        "permissionGroups": {
          "edges": [
            {
              "node": {
                "id": "string",
                "name": "Ava Chen",
                "userCanManage": true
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
| `data.permissionGroups.edges[].node.id` | string |  |
| `data.permissionGroups.edges[].node.name` | string |  |
| `data.permissionGroups.edges[].node.userCanManage` | boolean |  |
| `data.permissionGroups.pageInfo.endCursor` | string |  |
| `data.permissionGroups.pageInfo.hasNextPage` | boolean |  |

## Native endpoint

Through the native Nautical API, this operation is `POST graphql/` (base URL `https://api.mpconsole.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-permission-groups.md) for the provider-specific parameters and requirements.

