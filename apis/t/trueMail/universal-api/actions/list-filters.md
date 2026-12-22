# TrueMail: List Filters

Retrieves saved blocklist filters from TrueMail.

```
POST https://connect.mindcloud.co/v2/universal/apps/trueMail/actions/list-filters/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TrueMail `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trueMail/actions/list-filters/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trueMail/actions/list-filters/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterType` | string | no | Optional filter category to return. One of: `0`, `1`, `2`. |
| `page` | number | no | The result page to fetch. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filters": [
        {
          "createdAt": "string",
          "filterType": "string",
          "id": 1,
          "reason": "string",
          "updatedAt": "string",
          "userId": 1,
          "value": "string"
        }
      ],
      "pagination": {
        "currentPage": 1,
        "totalCount": 1,
        "totalPages": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filters` | array<object> |  |
| `filters[].createdAt` | string |  |
| `filters[].filterType` | string |  |
| `filters[].id` | number |  |
| `filters[].reason` | string |  |
| `filters[].updatedAt` | string |  |
| `filters[].userId` | number |  |
| `filters[].value` | string |  |
| `pagination.currentPage` | number |  |
| `pagination.totalCount` | number |  |
| `pagination.totalPages` | number |  |

## Native endpoint

Through the native TrueMail API, this operation is `GET /v1/filters` (base URL `https://api.mailcop.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-filters.md) for the provider-specific parameters and requirements.

