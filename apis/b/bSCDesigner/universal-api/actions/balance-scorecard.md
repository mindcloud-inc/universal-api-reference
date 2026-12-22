# BSC Designer: Balance Scorecard



```
POST https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/balance-scorecard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BSC Designer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/balance-scorecard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "docId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bSCDesigner/actions/balance-scorecard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "docId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `docId` | string | yes | Document id or alias to balance. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "indicatorGuid": "string",
      "indicatorName": "Ava Chen",
      "newWeight": 1,
      "oldWeight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `indicatorGuid` | string |  |
| `indicatorName` | string |  |
| `newWeight` | number |  |
| `oldWeight` | number |  |

## Native endpoint

Through the native BSC Designer API, this operation is `PUT /rest/api/document/:docId/kpi/weight-balance` (base URL `https://www.webbsc.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/balance-scorecard.md) for the provider-specific parameters and requirements.

