# Zoho PageSense: Total Stats Report

Retrieves a total stats report from Zoho PageSense.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/total-stats-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho PageSense `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/total-stats-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "portalName": "Ava Chen",
    "fullTrackingReports.startDate": "2026-05-07T12:00:00.000Z",
    "fullTrackingReports.endDate": "2026-05-07T12:00:00.000Z",
    "fullTrackingReports.primaryDimension": "string",
    "fullTrackingReports.metrics": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoPageSense/actions/total-stats-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "portalName": "Ava Chen",
      "fullTrackingReports.startDate": "2026-05-07T12:00:00.000Z",
      "fullTrackingReports.endDate": "2026-05-07T12:00:00.000Z",
      "fullTrackingReports.primaryDimension": "string",
      "fullTrackingReports.metrics": "string"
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
| `portalName` | string | yes | Portal identifier in the path. |
| `fullTrackingReports.startDate` | date | yes | Report start date in YYYY-MM-DD format. |
| `fullTrackingReports.endDate` | date | yes | Report end date in YYYY-MM-DD format. |
| `fullTrackingReports.primaryDimension` | string | yes | Dimension to group metrics by. |
| `fullTrackingReports.metrics` | list<string> | yes | Requested metric keys. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "fullTrackingReports": [
        {
          "averageTimeOnPage": 1,
          "bounceRate": 1,
          "entrances": 1,
          "exitRate": 1,
          "fullTrackingFirstDataTrackedTime": "string",
          "fullTrackingFirstDataTrackedTimeInLong": 1,
          "pageViews": 1,
          "success": true,
          "uniquePageViews": 1
        }
      ],
      "statusCode": "string",
      "statusString": "string",
      "timeTakenToProcessTheRequest": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `fullTrackingReports[].averageTimeOnPage` | number |  |
| `fullTrackingReports[].bounceRate` | number |  |
| `fullTrackingReports[].entrances` | number |  |
| `fullTrackingReports[].exitRate` | number |  |
| `fullTrackingReports[].fullTrackingFirstDataTrackedTime` | string |  |
| `fullTrackingReports[].fullTrackingFirstDataTrackedTimeInLong` | number |  |
| `fullTrackingReports[].pageViews` | number |  |
| `fullTrackingReports[].success` | boolean |  |
| `fullTrackingReports[].uniquePageViews` | number |  |
| `statusCode` | string |  |
| `statusString` | string |  |
| `timeTakenToProcessTheRequest` | string |  |

## Native endpoint

Through the native Zoho PageSense API, this operation is `POST /portal/:portalName/fulltrackingreports` (base URL `https://pagesense.zoho.com/pagesense/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/total-stats-report.md) for the provider-specific parameters and requirements.

