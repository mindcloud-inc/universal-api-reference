# CATS: List Job Statuses

Retrieves available job statuses from CATS.

```
POST https://connect.mindcloud.co/v2/universal/apps/cATS/actions/list-job-statuses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CATS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cATS/actions/list-job-statuses/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cATS/actions/list-job-statuses/run', {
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
      "Embedded": {
        "statuses": [
          {
            "id": 1,
            "Links": {
              "self": {
                "href": "https://example.com"
              }
            },
            "mapping": "string",
            "title": "string",
            "workflowId": 1
          }
        ]
      },
      "Links": {
        "self": {
          "href": "https://example.com"
        }
      },
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `Embedded.statuses[].id` | number |  |
| `Embedded.statuses[].Links.self.href` | string |  |
| `Embedded.statuses[].mapping` | string |  |
| `Embedded.statuses[].title` | string |  |
| `Embedded.statuses[].workflowId` | number |  |
| `Links.self.href` | string |  |
| `total` | number |  |

## Native endpoint

Through the native CATS API, this operation is `GET /jobs/statuses` (base URL `https://api.catsone.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-job-statuses.md) for the provider-specific parameters and requirements.

