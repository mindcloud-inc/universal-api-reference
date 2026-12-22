# Timizer: Share Team Activity Report

Creates a share link for a team activity report in Timizer.

```
POST https://connect.mindcloud.co/v2/universal/apps/timizer/actions/share-team-activity-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timizer/actions/share-team-activity-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timizer/actions/share-team-activity-report/run', {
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
| `activityReportId` | string | no | ID of the activity report. |
| `teamId` | string | no | ID of the team. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `token` | string |  |

## Native endpoint

Through the native Timizer API, this operation is `POST /app/admin-teams/:teamId/activity-reports/:activityReportId/share` (base URL `https://api.timizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/share-team-activity-report.md) for the provider-specific parameters and requirements.

