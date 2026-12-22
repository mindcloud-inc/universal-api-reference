# BSC Designer: Get Indicator Grouped Values By Date Range



```
POST https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-grouped-values-by-date-range/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BSC Designer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-grouped-values-by-date-range/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "guid": "string",
    "period": "string",
    "startDate": "string",
    "endDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-grouped-values-by-date-range/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string",
      "guid": "string",
      "period": "string",
      "startDate": "string",
      "endDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | string | yes | Document ID or alias. |
| `guid` | string | yes | Indicator GUID. |
| `period` | string | yes | Grouping period: DAY, WEEK, MONTH, QUARTER, HALF_YEAR, or YEAR. |
| `startDate` | string | yes | Start date in yyyy-MM-dd format. |
| `endDate` | string | yes | End date in yyyy-MM-dd format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": "string",
      "item": {},
      "period": "string",
      "start": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | string | End of the grouped interval. |
| `item` | object | Grouped indicator values in the requested range. |
| `period` | string | Grouping period. |
| `start` | string | Start of the grouped interval. |

## Native endpoint

Through the native BSC Designer API, this operation is `GET /rest/api/document/:docId/kpi/indicator/:guid/grouped-value/:period/:startDate/:endDate` (base URL `https://www.webbsc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-indicator-grouped-values-by-date-range.md) for the provider-specific parameters and requirements.

