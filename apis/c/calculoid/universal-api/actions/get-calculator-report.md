# Calculoid: Get Calculator Report



```
POST https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-calculator-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Calculoid `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-calculator-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "calculatorId": "109359",
    "tab": "view"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/calculoid/actions/get-calculator-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "calculatorId": "109359",
      "tab": "view"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `calculatorId` | string | yes | Calculoid calculator ID. Default: `50809`. Example: `109359`. |
| `tab` | string | yes | Report tab to load. Calculoid's app bundle requests calculator reports as /calculator/report/{calculatorId}/{tab}; use view for the default views report. Default: `view`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alerts": [
        {
          "msg": "string",
          "type": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alerts[].msg` | string |  |
| `alerts[].type` | string |  |

## Native endpoint

Through the native Calculoid API, this operation is `GET /calculator/report/:calculatorId/:tab` (base URL `https://api.calculoid.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-calculator-report.md) for the provider-specific parameters and requirements.

