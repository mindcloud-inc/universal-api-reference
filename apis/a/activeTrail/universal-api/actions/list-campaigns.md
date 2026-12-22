# ActiveTrail: List Campaigns

Retrieves a list of campaigns from ActiveTrail.

```
POST https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActiveTrail `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/list-campaigns/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activeTrail/actions/list-campaigns/run', {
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
| `contentCategoryId` | number | no | Limit campaigns to a content category. |
| `fromDate` | date | no | Only include campaigns from this date forward. |
| `mailingListId` | number | no | Limit campaigns to a mailing list. |
| `searchTerm` | string | no | Search campaigns by a free-text term. |
| `sendType` | string | no | Limit campaigns to a send type. |
| `toDate` | date | no | Only include campaigns up to this date. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ActiveTrail API returns.

## Native endpoint

Through the native ActiveTrail API, this operation is `GET /campaigns` (base URL `https://webapi.mymarketing.co.il/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

