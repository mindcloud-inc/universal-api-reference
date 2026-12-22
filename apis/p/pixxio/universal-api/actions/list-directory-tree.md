# pixx.io: List Directory Tree

Retrieves the directory tree from your pixx.io workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/list-directory-tree/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a pixx.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/list-directory-tree/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixxio/actions/list-directory-tree/run', {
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
      "children": [
        {}
      ],
      "parents": [
        {}
      ],
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `children` | array<object> |  |
| `parents` | array<object> |  |
| `success` | boolean |  |

## Native endpoint

Through the native pixx.io API, this operation is `GET /directories/tree` (base URL `https://mindcloudpixx260413.px.media/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-directory-tree.md) for the provider-specific parameters and requirements.

