# Avaza: List Schedule Series By IDs

Retrieves schedule series by IDs from Avaza.

```
POST https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-schedule-series-by-ids/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avaza `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-schedule-series-by-ids/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "scheduleseriesids": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avaza/actions/list-schedule-series-by-ids/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "scheduleseriesids": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `scheduleseriesids` | list<number> | yes |  |
| `updatedafter` | date | no |  |
| `schedulestartdatefrom` | date | no |  |
| `schedulestartdateto` | date | no |  |
| `scheduleenddatefrom` | date | no |  |
| `scheduleenddateto` | date | no |  |
| `userid` | number | no |  |
| `useremail` | string | no |  |
| `timesheetcategoryid` | number | no |  |
| `timesheetcategoryname` | string | no |  |
| `leavetypeid` | number | no |  |
| `projectid` | number | no |  |
| `companyid` | number | no |  |
| `pagesize` | number | no |  |
| `pagenumber` | number | no |  |
| `sort` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Avaza API returns.

## Native endpoint

Through the native Avaza API, this operation is `POST /api/ScheduleSeries` (base URL `https://api.avaza.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-schedule-series-by-ids.md) for the provider-specific parameters and requirements.

