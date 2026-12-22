# Listclean: List All Verification Lists

Retrieves all verification lists from Listclean.

```
POST https://connect.mindcloud.co/v2/universal/apps/listclean/actions/list-all-verification-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Listclean `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/listclean/actions/list-all-verification-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/listclean/actions/list-all-verification-lists/run', {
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
      "allow_download": 1,
      "analytics": {},
      "cost": {},
      "filename": "Ava Chen",
      "list_id": 1,
      "request_time": "string",
      "size_for_human": "string",
      "size_in_bytes": 1,
      "status": "string",
      "upload_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allow_download` | number | Whether downloads are available. |
| `analytics` | object | Verification analytics summary. |
| `cost` | object | Cost summary. |
| `filename` | string | List filename. |
| `list_id` | number | Verification list ID. |
| `request_time` | string | List request timestamp. |
| `size_for_human` | string | Human-readable file size. |
| `size_in_bytes` | number | List file size in bytes. |
| `status` | string | List processing status. |
| `upload_id` | string | Provider upload ID. |

## Native endpoint

Through the native Listclean API, this operation is `GET /lists/` (base URL `https://api.listclean.xyz/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-all-verification-lists.md) for the provider-specific parameters and requirements.

