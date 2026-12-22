# ActiveTrail: List Group Members

Retrieves members of a group from ActiveTrail.

```
POST https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/list-group-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActiveTrail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/list-group-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerStates": "ACTIVE",
    "id": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/list-group-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerStates": "ACTIVE",
      "id": 1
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
| `customerStates` | list<string> | yes | Choose the states of the contacts you want to get. One of: `ACTIVE`, `ALL`, `BOUNCED`, `CUSTOMER_REQUEST`, `INACTIVE`, `QUARANTINED`, `SPAM_COMPLIENT`. |
| `fromDate` | date | no | Only include members from this date forward. |
| `id` | number | yes | Group id. Can be found using the account groups endpoint or in the UI. |
| `searchTerm` | string | no | Search group members by a free-text term. |
| `toDate` | date | no | Only include members up to this date. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ActiveTrail API returns.

## Native endpoint

Through the native ActiveTrail API, this operation is `GET /groups/:id/members` (base URL `https://webapi.mymarketing.co.il/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-group-members.md) for the provider-specific parameters and requirements.

