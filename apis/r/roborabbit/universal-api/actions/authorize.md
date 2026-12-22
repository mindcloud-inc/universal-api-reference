# Roborabbit: Authorize



```
POST https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/authorize/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Roborabbit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/authorize/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roborabbit/actions/authorize/run', {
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
      "message": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Authorization status message from the Roborabbit auth check endpoint. |
| `workspace` | string | Workspace name associated with the provided API key. |

## Native endpoint

Through the native Roborabbit API, this operation is `GET /v1/auth` (base URL `https://api.roborabbit.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/authorize.md) for the provider-specific parameters and requirements.

