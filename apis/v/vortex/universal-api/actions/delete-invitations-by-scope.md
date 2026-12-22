# Vortex: Delete Invitations By Scope



```
POST https://connect.mindcloud.co/v2/universal/apps/vortex/actions/delete-invitations-by-scope/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vortex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vortex/actions/delete-invitations-by-scope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vortex/actions/delete-invitations-by-scope/run', {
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
      "scope": "string",
      "scopeType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `scope` | string |  |
| `scopeType` | string |  |

## Native endpoint

Through the native Vortex API, this operation is `DELETE /api/v1/invitations/by-scope/{scopeType}/{scope}` (base URL `https://api.vortexsoftware.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-invitations-by-scope.md) for the provider-specific parameters and requirements.

