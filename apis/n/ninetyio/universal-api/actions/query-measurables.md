# Ninety.io: Query Measurables

Retrieves measurables from Ninety.io with optional filters.

```
POST https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/query-measurables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ninety.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/query-measurables/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ninetyio/actions/query-measurables/run', {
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
| `excludeKpiIds[]` | array<string> | no | Array of Measurable Ids to exclude from the response |
| `pageIndex` | number | no | The page number to retrieve |
| `pageSize` | number | no | The number of items to retrieve per page |
| `periodInterval` | string | no | Limits results to Measurables with the specified period interval |
| `searchOwner` | string | no | The name of the owner of the Measurables to retrieve |
| `searchText` | string | no | Text to search for in the Measurable title or description |
| `searchTitle` | string | no | Text to search for in the Measurable title only |
| `sortField` | string | no | The field to sort Measurables by |
| `sortDirection` | string | no | The sort direction for the selected sort field |
| `unassignedOnly` | boolean | no | Only include Measurables that have no owner assigned |
| `userIds[]` | array<string> | no | An array of user Ids to filter Measurables by owner |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Ninety.io API returns.

## Native endpoint

Through the native Ninety.io API, this operation is `POST /v1/scorecard/kpis/query` (base URL `https://api.public.ninety.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-measurables.md) for the provider-specific parameters and requirements.

