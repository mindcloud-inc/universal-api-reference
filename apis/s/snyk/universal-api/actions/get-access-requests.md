# Snyk: List Access Requests

Retrieves access requests for the current Snyk user.

```
POST https://connect.mindcloud.co/v2/universal/apps/snyk/actions/get-access-requests/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Snyk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snyk/actions/get-access-requests/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snyk/actions/get-access-requests/run', {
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
      "data": [
        {}
      ],
      "jsonapi": {},
      "links": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Access requests for the current user. |
| `jsonapi` | object | JSON:API metadata. |
| `links` | object | Self link for the request. |

## Native endpoint

Through the native Snyk API, this operation is `GET /self/access_requests` (base URL `https://api.snyk.io/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-access-requests.md) for the provider-specific parameters and requirements.

