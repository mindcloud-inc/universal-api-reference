# Zenoti: Get Memberships Report



```
POST https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-memberships/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenoti `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-memberships/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-memberships/run', {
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
| `centers[]` | array | no |  |
| `centers[].center` | list | no |  |
| `membershipStatus[].status` | list | no |  |
| `membershipType[].type` | list | no |  |
| `dateType` | list | no |  |
| `startDate` | date | no |  |
| `endDate` | date | no |  |
| `liabilityType` | list | no |  |
| `gracePeriod` | boolean | no | Default: `false`. |
| `membershipStatus[]` | array | no |  |
| `membershipType[]` | array | no |  |
| `includeTotal` | boolean | no | Default: `false`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Zenoti API returns.

## Native endpoint

Through the native Zenoti API, this operation is `POST reports/memberships/flat_file` (base URL `https://api.zenoti.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-memberships.md) for the provider-specific parameters and requirements.

