# Avaza: List Timesheets

Retrieves timesheets from Avaza.

```
POST https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-timesheets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avaza `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-timesheets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-timesheets/run', {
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
| `updatedafter` | date | no |  |
| `entrydatefrom` | date | no |  |
| `entrydateto` | date | no |  |
| `userid` | number | no | The UserID of a timesheet user to filter timesheets for. Only api users with certain higher roles can see timesheets across multiple users. |
| `useremail` | string | no |  |
| `categoryname` | string | no |  |
| `timesheetentryapprovalstatuscode` | string | no |  |
| `projectid` | number | no |  |
| `taskid` | number | no |  |
| `isbillable` | boolean | no |  |
| `isinvoiced` | boolean | no |  |
| `istimerrunning` | boolean | no |  |
| `includeinvoicedetails` | boolean | no | Defaults to false. When true, the InvoiceIDFK value will be included in the response. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Avaza API returns.

## Native endpoint

Through the native Avaza API, this operation is `GET /api/Timesheet` (base URL `https://api.avaza.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-timesheets.md) for the provider-specific parameters and requirements.

