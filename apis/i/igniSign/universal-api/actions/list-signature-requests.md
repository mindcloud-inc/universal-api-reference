# IgniSign: List Signature Requests



```
POST https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/list-signature-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IgniSign `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/list-signature-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/igniSign/actions/list-signature-requests/run', {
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
      "paginationData": {
        "nbEventsPerPage": 1,
        "page": 1,
        "total": 1
      },
      "signatureRequests": [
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
| `paginationData.nbEventsPerPage` | number |  |
| `paginationData.page` | number |  |
| `paginationData.total` | number |  |
| `signatureRequests` | array<object> |  |

## Native endpoint

Through the native IgniSign API, this operation is `GET /v4/applications/:appId/envs/:appEnv/signature-requests` (base URL `https://api.ignisign.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-signature-requests.md) for the provider-specific parameters and requirements.

