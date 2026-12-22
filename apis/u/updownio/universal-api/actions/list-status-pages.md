# updown.io: List Status Pages

Retrieves all status pages from updown.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-status-pages/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a updown.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-status-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-status-pages/run', {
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
      "access_key": "string",
      "checks": [
        "string"
      ],
      "description": "string",
      "name": "Ava Chen",
      "token": "string",
      "url": "https://example.com",
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `access_key` | string | Protected-page access key. |
| `checks` | array<string> | Check tokens shown on the page. |
| `description` | string | Status page description. |
| `name` | string | Status page name. |
| `token` | string | Status page token. |
| `url` | string | Public status page URL. |
| `visibility` | string | Status page visibility. |

## Native endpoint

Through the native updown.io API, this operation is `GET /status_pages` (base URL `https://updown.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-status-pages.md) for the provider-specific parameters and requirements.

