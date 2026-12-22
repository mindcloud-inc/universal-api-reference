# Nango: Get Integration Functions Config



```
POST https://connect.mindcloud.co/v2/universal/apps/nango/actions/get-integration-functions-config/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nango `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nango/actions/get-integration-functions-config/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nango/actions/get-integration-functions-config/run', {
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
      "actions": [
        {}
      ],
      "providerConfigKey": "string",
      "syncs": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actions` | array<object> |  |
| `providerConfigKey` | string |  |
| `syncs` | array<object> |  |

## Native endpoint

Through the native Nango API, this operation is `GET /scripts/config` (base URL `https://api.nango.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-integration-functions-config.md) for the provider-specific parameters and requirements.

