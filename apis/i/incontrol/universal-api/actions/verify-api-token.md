# Incontrol: Verify API Token

Verifies an Incontrol API token and returns its scope.

```
POST https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/verify-api-token/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Incontrol `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/verify-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/verify-api-token/run', {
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
      "level": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `level` | string | Token scope level. Documented values are organization or endpoint. |

## Native endpoint

Through the native Incontrol API, this operation is `GET /api/v1/testtoken` (base URL `https://portal.incontrol.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-api-token.md) for the provider-specific parameters and requirements.

