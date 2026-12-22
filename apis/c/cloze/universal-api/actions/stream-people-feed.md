# Cloze: Stream People Feed

Retrieves the people feed from Cloze.

```
POST https://connect.mindcloud.co/v2/universal/apps/cloze/actions/stream-people-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloze `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloze/actions/stream-people-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloze/actions/stream-people-feed/run', {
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
| `cursor` | string | no | Cursor returned by the previous feed response. |
| `freeformquery` | string | no | Natural-language or UI-style Cloze query expression on the initial request. |
| `includeauditedchanges` | boolean | no | Return change audit details in results for each delivered person. |
| `keysonly` | boolean | no | Return only the syncKey field for each record. |
| `modifiedafter` | string | no | UTC milliseconds or now. Set on the initial request to control the feed starting point. |
| `pagesize` | number | no | Limit results per batch. Set on the initial request. |
| `scope` | string | no | Scope of matching relations. Set on the initial request. |
| `segment` | string | no | Filter by segment on the initial request. |
| `stage` | list<string> | no | Filter by stage on the initial request. One of: `current`, `future`, `lead`, `out`, `past`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availablecount": 1,
      "cursor": "string",
      "errorcode": 1,
      "people": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availablecount` | number | Count of currently available records |
| `cursor` | string | Cursor for the next batch |
| `errorcode` | number | Error code. 0 means success |
| `people[]` | array<object> | Array of streamed person records |
| `people[].assignee` | string | Assignee email |
| `people[].direct` | string | Direct identifier |
| `people[].name` | string | Full name |
| `people[].segment` | string | Segment |
| `people[].stage` | string | Stage |

## Native endpoint

Through the native Cloze API, this operation is `GET /v1/people/feed` (base URL `https://api.cloze.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/stream-people-feed.md) for the provider-specific parameters and requirements.

