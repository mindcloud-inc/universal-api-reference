# SuperSend: List Announcements

Retrieves announcements from SuperSend.

```
POST https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-announcements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperSend `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-announcements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superSend/actions/list-announcements/run', {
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
      "announcements": [
        {
          "id": "string",
          "link": "https://example.com",
          "message": "string",
          "severity": "string",
          "source": "string",
          "title": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `announcements[].id` | string |  |
| `announcements[].link` | string |  |
| `announcements[].message` | string |  |
| `announcements[].severity` | string |  |
| `announcements[].source` | string |  |
| `announcements[].title` | string |  |

## Native endpoint

Through the native SuperSend API, this operation is `GET /announcements` (base URL `https://api.supersend.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-announcements.md) for the provider-specific parameters and requirements.

