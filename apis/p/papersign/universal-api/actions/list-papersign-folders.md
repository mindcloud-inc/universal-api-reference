# Papersign: List Papersign Folders



```
POST https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Papersign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-folders/run', {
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
      "has_more": true,
      "limit": 1,
      "results": {
        "folders": [
          {
            "id": 1,
            "name": "Ava Chen",
            "parent_id": 1,
            "space_id": 1
          }
        ]
      },
      "skip": 1,
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `has_more` | boolean | Whether more folders are available. |
| `limit` | number | The page size used for the response. |
| `results.folders[].id` | number | The unique identifier of the folder. |
| `results.folders[].name` | string | The name of the folder. |
| `results.folders[].parent_id` | number | The unique identifier of the parent folder. |
| `results.folders[].space_id` | number | The unique identifier of the space. |
| `skip` | number | The number of skipped records. |
| `status` | string | Response status. |
| `total` | number | The total number of folders. |

## Native endpoint

Through the native Papersign API, this operation is `GET /papersign/folders` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-papersign-folders.md) for the provider-specific parameters and requirements.

