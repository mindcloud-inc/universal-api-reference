# Geotab: List Diagnostics

Lists diagnostic definitions by name so you can find diagnostic IDs for measurements such as odometer, engine hours, and total idle hours.

```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-diagnostics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-diagnostics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-diagnostics/run', {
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
| `name` | string | no | Example: `%idle%`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resultsLimit` | number | no | Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "controller": {
        "id": "string"
      },
      "diagnosticType": "string",
      "engineType": "string",
      "faultResetMode": "string",
      "id": "string",
      "isLogGuaranteedOnEstimateError": true,
      "name": "Ava Chen",
      "source": "string",
      "unitOfMeasure": "string",
      "validLoggingPeriod": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `controller.id` | string |  |
| `diagnosticType` | string |  |
| `engineType` | string |  |
| `faultResetMode` | string |  |
| `id` | string |  |
| `isLogGuaranteedOnEstimateError` | boolean |  |
| `name` | string |  |
| `source` | string |  |
| `unitOfMeasure` | string |  |
| `validLoggingPeriod` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST /` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-diagnostics.md) for the provider-specific parameters and requirements.

