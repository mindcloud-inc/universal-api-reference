# ChipBot: Get Video Analytics Summary



```
POST https://connect.mindcloud.co/v2/universal/apps/chipBot/actions/get-video-analytics-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChipBot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chipBot/actions/get-video-analytics-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "string",
    "startDate": "string",
    "tz": "string",
    "videoExpId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chipBot/actions/get-video-analytics-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "string",
      "startDate": "string",
      "tz": "string",
      "videoExpId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | yes | The report end timestamp in ISO-8601 format. |
| `startDate` | string | yes | The report start timestamp in ISO-8601 format. |
| `tz` | string | yes | The timezone offset used by the report window, for example -06:00. |
| `videoExpId` | string | yes | The video experience identifier, for example videxp_xxx. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "videoExpAvgViewTime": {
          "current": [
            {
              "count": 1,
              "date": "2026-05-07T12:00:00.000Z"
            }
          ]
        },
        "videoExpBtnClicks": {
          "current": [
            {}
          ]
        },
        "videoExpViews": {
          "current": [
            {
              "count": 1,
              "date": "2026-05-07T12:00:00.000Z"
            }
          ]
        }
      },
      "status": "string",
      "timestamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Analytics summary payload. |
| `data.videoExpAvgViewTime.current` | array<object> | Current average-view-time series. |
| `data.videoExpAvgViewTime.current[].count` | number | Series count value. |
| `data.videoExpAvgViewTime.current[].date` | date | Series date. |
| `data.videoExpBtnClicks.current` | array<object> | Current button-click series. |
| `data.videoExpViews.current` | array<object> | Current view series. |
| `data.videoExpViews.current[].count` | number | Series count value. |
| `data.videoExpViews.current[].date` | date | Series date. |
| `status` | string | Provider response status. |
| `timestamp` | date | Provider timestamp. |

## Native endpoint

Through the native ChipBot API, this operation is `GET /api/v2/connect/accounts/:accountId/domains/:domainId/video-exp/:videoExpId/reporting/summary` (base URL `https://getchipbot.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-analytics-summary.md) for the provider-specific parameters and requirements.

