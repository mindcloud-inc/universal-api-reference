# Bridgit Bench: Search Account Activities



```
POST https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-account-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridgit Bench `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-account-activities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "predicates.personIds[]": [
      1
    ],
    "predicates.projectIds[]": [
      1
    ],
    "predicates.triggeredByUserIds[]": [
      1
    ],
    "predicates.activityTypes[]": [
      "string"
    ],
    "predicates.triggeredByIntegrations": true,
    "predicates.triggeredByUsers": true,
    "predicates.groupingIds[]": [
      1
    ],
    "predicates.includeBlankGroupIds": true,
    "predicates.activityTypeSearch": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/search-account-activities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "predicates.personIds[]": [1],
      "predicates.projectIds[]": [1],
      "predicates.triggeredByUserIds[]": [1],
      "predicates.activityTypes[]": ["string"],
      "predicates.triggeredByIntegrations": true,
      "predicates.triggeredByUsers": true,
      "predicates.groupingIds[]": [1],
      "predicates.includeBlankGroupIds": true,
      "predicates.activityTypeSearch": "string"
    },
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
| `accountId` | number | yes | The account ID (must be greater than zero) |
| `predicates` | object | no |  |
| `predicates.personIds[]` | array<number> | yes |  |
| `predicates.projectIds[]` | array<number> | yes |  |
| `predicates.happenedFrom` | date | no |  |
| `predicates.happenedTo` | date | no |  |
| `predicates.triggeredByUserIds[]` | array<number> | yes |  |
| `predicates.activityTypes[]` | array<string> | yes |  |
| `predicates.triggeredByIntegrations` | boolean | yes |  |
| `predicates.triggeredByUsers` | boolean | yes |  |
| `predicates.groupingIds[]` | array<number> | yes |  |
| `predicates.includeBlankGroupIds` | boolean | yes |  |
| `predicates.activityTypeSearch` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Bridgit Bench API returns.

## Native endpoint

Through the native Bridgit Bench API, this operation is `POST /rp/api/v1/accounts/:accountId/activities/_filter` (base URL `https://bench.gobridgit.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-account-activities.md) for the provider-specific parameters and requirements.

