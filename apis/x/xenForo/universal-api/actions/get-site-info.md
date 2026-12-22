# XenForo: Get Site Info

Retrieves site and API information from XenForo.

```
POST https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-site-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XenForo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-site-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-site-info/run', {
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
      "api_url": "https://example.com",
      "base_url": "https://example.com",
      "key[allow_all_scopes]": true,
      "key[scopes]": [
        "string"
      ],
      "key[type]": "string",
      "key[user_id]": 1,
      "site_title": "string",
      "version_id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `api_url` | string |  |
| `base_url` | string |  |
| `key[allow_all_scopes]` | boolean |  |
| `key[scopes]` | array<string> |  |
| `key[type]` | string |  |
| `key[user_id]` | number |  |
| `site_title` | string |  |
| `version_id` | number |  |

## Native endpoint

Through the native XenForo API, this operation is `GET /index/` (base URL `{{credentials.baseUrl}}/2310/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-site-info.md) for the provider-specific parameters and requirements.

