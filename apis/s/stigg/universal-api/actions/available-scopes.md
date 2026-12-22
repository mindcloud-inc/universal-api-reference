# Stigg: Available Scopes



```
POST https://connect.mindcloud.co/v2/universal/apps/stigg/actions/available-scopes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stigg `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stigg/actions/available-scopes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stigg/actions/available-scopes/run', {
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
      "id": "string",
      "items": [
        {}
      ],
      "message": "string",
      "refId": "string",
      "status": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Stigg object ID or result identifier. |
| `items` | array<object> | Returned objects for list responses. |
| `message` | string | Provider message or operation detail. |
| `refId` | string | Stigg reference ID when present. |
| `status` | string | Result status. |
| `success` | boolean | Whether the operation completed successfully. |

## Native endpoint

Through the native Stigg API, this operation is `POST /graphql` (base URL `https://api.stigg.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/available-scopes.md) for the provider-specific parameters and requirements.

