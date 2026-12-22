# TestDome: List Candidates

Retrieves candidates from TestDome.

```
POST https://connect.mindcloud.co/v2/universal/apps/testDome/actions/list-candidates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TestDome `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testDome/actions/list-candidates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testDome/actions/list-candidates/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `expand` | list<string> | no |  |
| `filterArchived` | boolean | no |  |
| `filterMaxScore` | number | no |  |
| `filterMinScore` | number | no |  |
| `filterStatus` | list<string> | no |  |
| `filterTerm` | string | no |  |
| `filterTests` | list<number> | no |  |
| `select` | list<string> | no |  |
| `sort` | list<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_links": {},
      "hasMoreItems": true,
      "skip": 1,
      "top": 1,
      "totalCount": 1,
      "value": [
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
| `_links` | object | Dictionary |
| `hasMoreItems` | boolean |  |
| `skip` | number |  |
| `top` | number |  |
| `totalCount` | number |  |
| `value` | array<object> | CandidateModel[] |

## Native endpoint

Through the native TestDome API, this operation is `GET /candidates` (base URL `https://api.staging.testdome.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-candidates.md) for the provider-specific parameters and requirements.

