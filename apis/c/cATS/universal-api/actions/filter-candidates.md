# CATS: Filter Candidates

Finds candidates in CATS by filter criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/cATS/actions/filter-candidates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CATS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cATS/actions/filter-candidates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "field": "first_name",
    "filter": "contains",
    "value": "MindCloud"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cATS/actions/filter-candidates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "field": "first_name",
      "filter": "contains",
      "value": "MindCloud"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `field` | string | yes | The field to filter on. Example: `first_name`. |
| `filter` | string | yes | The filter operator to use. Example: `contains`. |
| `value` | string | yes | The value to filter by. Example: `MindCloud`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native CATS API returns.

## Native endpoint

Through the native CATS API, this operation is `POST /candidates/search` (base URL `https://api.catsone.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/filter-candidates.md) for the provider-specific parameters and requirements.

