# BSC Designer: Get Indicator Value



```
POST https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-value/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BSC Designer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-value/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string",
    "guid": "string",
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-value/run', {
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
      "date": "string"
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
| `date` | string | yes | Date in yyyy-MM-dd format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseline": 1,
      "baselineDate": "string",
      "date": "string",
      "item": {},
      "max": 1,
      "maxDate": "string",
      "min": 1,
      "minDate": "string",
      "target": 1,
      "targetDate": "string",
      "value": 1,
      "valueDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseline` | number | Baseline value. |
| `baselineDate` | string | Date for the baseline value. |
| `date` | string | Requested date. |
| `item` | object | Indicator metadata. |
| `max` | number | Maximum threshold. |
| `maxDate` | string | Date for the maximum threshold. |
| `min` | number | Minimum threshold. |
| `minDate` | string | Date for the minimum threshold. |
| `target` | number | Target value. |
| `targetDate` | string | Date for the target value. |
| `value` | number | Indicator value. |
| `valueDate` | string | Date for the indicator value. |

## Native endpoint

Through the native BSC Designer API, this operation is `GET /rest/api/document/:docId/kpi/indicator/:guid/value/:date` (base URL `https://www.webbsc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-indicator-value.md) for the provider-specific parameters and requirements.

