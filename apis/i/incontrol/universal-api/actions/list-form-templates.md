# Incontrol: List Form Templates

Retrieves a list of form templates from Incontrol.

```
POST https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/list-form-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Incontrol `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/list-form-templates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/incontrol/actions/list-form-templates/run', {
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
      "count": 1,
      "page": 1,
      "perPage": 1,
      "response": [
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
| `count` | number | Number of records returned in this page. |
| `page` | number | Current page number. |
| `perPage` | number | Page size used by the API. |
| `response` | array<object> | Form templates returned for the current page. |

## Native endpoint

Through the native Incontrol API, this operation is `GET /api/v1/formtemplate` (base URL `https://portal.incontrol.app`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-form-templates.md) for the provider-specific parameters and requirements.

