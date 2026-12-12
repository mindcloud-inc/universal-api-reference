# Geotab: List Diagnostics

Lists diagnostic definitions by name so you can find diagnostic IDs for measurements such as odometer, engine hours, and total idle hours.

```
GET https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-diagnostics
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Geotab `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-diagnostics?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-diagnostics?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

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

