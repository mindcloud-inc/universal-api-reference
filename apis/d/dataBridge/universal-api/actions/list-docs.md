# DataBridge: List Docs

Retrieves documents from the DataBridge workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/list-docs/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DataBridge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/list-docs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dataBridge/actions/list-docs/run', {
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
      "documents": [
        {}
      ],
      "folderCounts": {},
      "hasMore": true,
      "limit": 1,
      "nextSkip": {},
      "returnedCount": 1,
      "skip": 1,
      "statusCounts": {},
      "totalCount": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `documents` | array<object> |  |
| `folderCounts` | object |  |
| `hasMore` | boolean |  |
| `limit` | number |  |
| `nextSkip` | object |  |
| `returnedCount` | number |  |
| `skip` | number |  |
| `statusCounts` | object |  |
| `totalCount` | object |  |

## Native endpoint

Through the native DataBridge API, this operation is `POST /documents` (base URL `https://api.morphik.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-docs.md) for the provider-specific parameters and requirements.

