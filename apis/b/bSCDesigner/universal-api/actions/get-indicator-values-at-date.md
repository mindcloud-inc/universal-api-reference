# BSC Designer: Get Indicator Values At Date



```
POST https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-values-at-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BSC Designer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-values-at-date/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentId": "string",
    "indicatorGuid": "string",
    "date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/get-indicator-values-at-date/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentId": "string",
      "indicatorGuid": "string",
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
| `documentId` | string | yes | Document ID. |
| `indicatorGuid` | string | yes | Indicator GUID. |
| `date` | string | yes | Date in yyyy-MM-dd format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseline": 1,
      "max": 1,
      "min": 1,
      "score": 1,
      "target": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseline` | number | Baseline at the requested date. |
| `max` | number | Maximum threshold at the requested date. |
| `min` | number | Minimum threshold at the requested date. |
| `score` | number | Indicator score at the requested date. |
| `target` | number | Target at the requested date. |

## Native endpoint

Through the native BSC Designer API, this operation is `GET /rest/api/document/:documentId/kpi/indicator/:indicatorGuid/values/:date` (base URL `https://www.webbsc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-indicator-values-at-date.md) for the provider-specific parameters and requirements.

