# Hoversignal: List Easter Egg Hooks



```
POST https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/list-easter-egg-hooks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hoversignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/list-easter-egg-hooks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/list-easter-egg-hooks/run', {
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
      "hooks": [
        {
          "createdAt": "string",
          "errorCount": 1,
          "id": "string",
          "topic": "string",
          "url": "https://example.com"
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
| `hooks` | array<object> | The list of hooks for this Hoversignal hook surface. |
| `hooks[].createdAt` | string | When the hook was created. |
| `hooks[].errorCount` | number | The number of recent delivery errors for the hook. |
| `hooks[].id` | string | The hook identifier. |
| `hooks[].topic` | string | The hook topic. |
| `hooks[].url` | string | The destination URL for the hook. |

## Native endpoint

Through the native Hoversignal API, this operation is `GET /api/v1/hooks/easterEgg` (base URL `https://app.hoversignal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-easter-egg-hooks.md) for the provider-specific parameters and requirements.

