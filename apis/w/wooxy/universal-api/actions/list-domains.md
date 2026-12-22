# Wooxy: List Domains

Finds domains in your Wooxy account.

```
POST https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/list-domains/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wooxy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/list-domains/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/list-domains/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "data": {
        "createdAt": "string",
        "domain": "string",
        "domainId": "string",
        "isTrial": true
      },
      "errors": [
        "string"
      ],
      "limit": 1,
      "offset": 1,
      "result": true,
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `data.createdAt` | string |  |
| `data.domain` | string |  |
| `data.domainId` | string |  |
| `data.isTrial` | boolean |  |
| `errors` | array<string> |  |
| `limit` | number |  |
| `offset` | number |  |
| `result` | boolean |  |
| `totalCount` | number |  |

## Native endpoint

Through the native Wooxy API, this operation is `POST v3/domain/find` (base URL `https://api.wooxy.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-domains.md) for the provider-specific parameters and requirements.

