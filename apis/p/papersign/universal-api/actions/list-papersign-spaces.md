# Papersign: List Papersign Spaces



```
POST https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-spaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Papersign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-spaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/papersign/actions/list-papersign-spaces/run', {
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
        "spaces": [
          {
            "allow_team_access": true,
            "id": 1,
            "name": "Ava Chen",
            "root_folder_id": 1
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
| `has_more` | boolean | Whether more spaces are available. |
| `limit` | number | The page size used for the response. |
| `results.spaces[].allow_team_access` | boolean | Whether team access is allowed for the space. |
| `results.spaces[].id` | number | The unique identifier of the space. |
| `results.spaces[].name` | string | The name of the space. |
| `results.spaces[].root_folder_id` | number | The unique identifier of the root folder. |
| `skip` | number | The number of skipped records. |
| `status` | string | Response status. |
| `total` | number | The total number of spaces. |

## Native endpoint

Through the native Papersign API, this operation is `GET /papersign/spaces` (base URL `https://api.paperform.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-papersign-spaces.md) for the provider-specific parameters and requirements.

