# Geotab: List Status Data

Lists readings for a device and diagnostic over a date range. Geotab may interpolate readings at the date boundaries.

```
GET https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-status-data
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Geotab `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-status-data?connectionId=$CONNECTION_ID&deviceId=b123&diagnosticId=string&fromDate=2026-11-01T00%3A00%3A00Z&toDate=2026-12-01T00%3A00%3A00Z" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "deviceId": "b123",
  "diagnosticId": "string",
  "fromDate": "2026-11-01T00:00:00Z",
  "toDate": "2026-12-01T00:00:00Z"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-status-data?${params}`, {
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
| `deviceId` | string | yes | Example: `b123`. |
| `diagnosticId` | string | yes |  |
| `fromDate` | date | yes | Example: `2026-11-01T00:00:00Z`. |
| `toDate` | date | yes | Example: `2026-12-01T00:00:00Z`. |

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
      "controller": "string",
      "data": 1,
      "dateTime": "string",
      "device": {
        "id": "string"
      },
      "diagnostic": {
        "id": "string"
      },
      "id": "string",
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `controller` | string |  |
| `data` | number |  |
| `dateTime` | string |  |
| `device.id` | string |  |
| `diagnostic.id` | string |  |
| `id` | string |  |
| `version` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST /` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-status-data.md) for the provider-specific parameters and requirements.

