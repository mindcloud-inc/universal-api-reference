# CodeSubmit: List Assessments



```
POST https://connect.mindcloud.co/v2/universal/apps/codeSubmit/actions/list-assessments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CodeSubmit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/codeSubmit/actions/list-assessments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/codeSubmit/actions/list-assessments/run', {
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
      "count": 1,
      "next": "string",
      "previous": "string",
      "results": [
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
| `count` | number | Total assessments returned by this query. |
| `next` | string | Pagination cursor or URL for the next page, when present. |
| `previous` | string | Pagination cursor or URL for the previous page, when present. |
| `results` | array<object> | Assessment result rows. |

## Native endpoint

Through the native CodeSubmit API, this operation is `GET /api/external/tests` (base URL `https://app.codesubmit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assessments.md) for the provider-specific parameters and requirements.

