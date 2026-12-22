# 4HSE: List Certificates

Retrieves certificates from 4HSE.

```
POST https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-certificates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a 4HSE `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-certificates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hSE/actions/list-certificates/run', {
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
      "actionType": "string",
      "certificateId": "string",
      "dateExpire": "2026-05-07T12:00:00.000Z",
      "dateRelease": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "permission": "string",
      "resourceId": "string",
      "resourceName": "Ava Chen",
      "tenantId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionType` | string | Certificate action type |
| `certificateId` | string | Certificate identifier |
| `dateExpire` | date | Expiry date |
| `dateRelease` | date | Release date |
| `name` | string | Certificate name |
| `permission` | string | Permission level |
| `resourceId` | string | Resource identifier |
| `resourceName` | string | Resource name |
| `tenantId` | string | Project identifier |

## Native endpoint

Through the native 4HSE API, this operation is `POST /v2/certificate/index` (base URL `https://service.4hse.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-certificates.md) for the provider-specific parameters and requirements.

