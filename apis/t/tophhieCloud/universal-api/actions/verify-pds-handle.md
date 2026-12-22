# Tophhie Cloud: Verify PDS Handle

Verifies PDS handle availability in Tophhie Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/verify-pds-handle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/verify-pds-handle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/verify-pds-handle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "handle": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handle` | string | yes | Handle to check. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "available": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `available` | boolean | Whether the handle is available. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /pds/verifyHandle` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-pds-handle.md) for the provider-specific parameters and requirements.

