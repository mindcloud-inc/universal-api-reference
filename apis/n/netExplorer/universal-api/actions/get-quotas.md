# NetExplorer: List Quotas



```
POST https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-quotas/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NetExplorer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-quotas/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/netExplorer/actions/get-quotas/run', {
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
      "folder": {
        "folder": 1,
        "quota": "string",
        "used": 1
      },
      "platform": {
        "quota": 1,
        "used": 1
      },
      "user": {
        "quota": "string",
        "used": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folder.folder` | number |  |
| `folder.quota` | string |  |
| `folder.used` | number |  |
| `platform.quota` | number |  |
| `platform.used` | number |  |
| `user.quota` | string |  |
| `user.used` | number |  |

## Native endpoint

Through the native NetExplorer API, this operation is `GET /quotas` (base URL `{{credentials.platformBaseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-quotas.md) for the provider-specific parameters and requirements.

