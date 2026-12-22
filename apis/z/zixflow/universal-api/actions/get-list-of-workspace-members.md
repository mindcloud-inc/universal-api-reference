# Zixflow: Get List of Workspace Members

Retrieves workspace members from Zixflow.

```
POST https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-list-of-workspace-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zixflow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-list-of-workspace-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zixflow/actions/get-list-of-workspace-members/run', {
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
      "data": [
        "string"
      ],
      "message": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array | Workspace member rows returned by Zixflow. |
| `message` | string | Provider success or error message. |
| `status` | boolean | Whether the workspace-members request succeeded. |

## Native endpoint

Through the native Zixflow API, this operation is `GET /workspace-members` (base URL `https://api.zixflow.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-list-of-workspace-members.md) for the provider-specific parameters and requirements.

