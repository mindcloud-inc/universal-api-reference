# WaiverFile: Get Waiver Page Count by Date Range

Retrieves waiver page count from WaiverFile by date range.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/get-waiver-page-count-by-date-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverFile `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/get-waiver-page-count-by-date-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "2026-05-07T12:00:00.000Z",
    "endDate": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverFile/actions/get-waiver-page-count-by-date-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "2026-05-07T12:00:00.000Z",
      "endDate": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | date | yes |  |
| `endDate` | date | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pageCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pageCount` | number |  |

## Native endpoint

Through the native WaiverFile API, this operation is `GET /GetAllWaiversByDateRangePageCount` (base URL `https://api.waiverfile.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-waiver-page-count-by-date-range.md) for the provider-specific parameters and requirements.

