# ServiceTitan: List Activities

Retrieves activities from ServiceTitan.

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-activities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-activities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/list-activities/run', {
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
| `includeTotal` | boolean | no | Whether total count should be returned Default: `true`. |
| `createdBefore` | string | no | Return items created before certain date/time (in UTC) |
| `createdOnOrAfter` | string | no | Return items created on or after certain date/time (in UTC) |
| `modifiedBefore` | string | no | Return items modified before certain date/time (in UTC) |
| `modifiedOnOrAfter` | string | no | Return items modified on or after certain date/time (in UTC) |
| `active` | list | no | What kind of items should be returned (only active items will be returned by default) Values: [True, Any, False] Default: `Any`. |
| `sort` | string | no | Applies sorting by specified fields |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `GET timesheets/v2/tenant/{{credentials.tenant}}/activities` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-activities.md) for the provider-specific parameters and requirements.

