# OpenFEC: Search Candidates

Finds candidates in OpenFEC by search terms.

```
POST https://connect.mindcloud.co/v2/universal/apps/openFEC/actions/search-candidates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OpenFEC `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openFEC/actions/search-candidates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openFEC/actions/search-candidates/run', {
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
| `q` | string | no | Candidate name search text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "candidate_id": "string",
      "cycles": [
        1
      ],
      "district": "string",
      "name": "Ava Chen",
      "office": "string",
      "office_full": "string",
      "party": "string",
      "party_full": "string",
      "principal_committees": [
        {}
      ],
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `candidate_id` | string |  |
| `cycles` | array<number> |  |
| `district` | string |  |
| `name` | string |  |
| `office` | string |  |
| `office_full` | string |  |
| `party` | string |  |
| `party_full` | string |  |
| `principal_committees` | array<object> |  |
| `state` | string |  |

## Native endpoint

Through the native OpenFEC API, this operation is `GET /candidates/search/` (base URL `https://api.open.fec.gov/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-candidates.md) for the provider-specific parameters and requirements.

