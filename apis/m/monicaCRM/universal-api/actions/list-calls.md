# Monica CRM: List Calls

Retrieves calls from Monica CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/list-calls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Monica CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/list-calls/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monicaCRM/actions/list-calls/run', {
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
      "links": {
        "first": "https://example.com",
        "last": "https://example.com",
        "next": "https://example.com",
        "prev": "https://example.com"
      },
      "meta": {
        "current_page": 1,
        "from": 1,
        "last_page": 1,
        "path": "string",
        "per_page": 1,
        "statistics": [
          {}
        ],
        "to": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> |  |
| `links.first` | string |  |
| `links.last` | string |  |
| `links.next` | string |  |
| `links.prev` | string |  |
| `meta.current_page` | number |  |
| `meta.from` | number |  |
| `meta.last_page` | number |  |
| `meta.path` | string |  |
| `meta.per_page` | number |  |
| `meta.statistics` | array<object> |  |
| `meta.to` | number |  |
| `meta.total` | number |  |

## Native endpoint

Through the native Monica CRM API, this operation is `GET /calls` (base URL `https://app.monicahq.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-calls.md) for the provider-specific parameters and requirements.

