# Hoversignal: Get Site Script Id



```
POST https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/get-site-script-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hoversignal `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/get-site-script-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hoversignal/actions/get-site-script-id/run', {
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
      "scriptId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `scriptId` | string | The site script identifier for the authenticated Hoversignal site. |

## Native endpoint

Through the native Hoversignal API, this operation is `GET /api/v1/sites/ScriptId` (base URL `https://app.hoversignal.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-site-script-id.md) for the provider-specific parameters and requirements.

