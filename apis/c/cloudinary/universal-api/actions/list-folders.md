# Cloudinary: List Folders

Retrieves folders from your Cloudinary account.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/list-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudinary `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/list-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudinary/actions/list-folders/run', {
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
      "folders": [
        {}
      ],
      "next_cursor": "string",
      "total_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folders` | array<object> | Folders returned by Cloudinary. |
| `next_cursor` | string | Cursor for the next page when present. |
| `total_count` | number | Total number of folders returned. |

## Native endpoint

Through the native Cloudinary API, this operation is `GET /folders` (base URL `https://api.cloudinary.com/v1_1/{{credentials.cloudName}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-folders.md) for the provider-specific parameters and requirements.

