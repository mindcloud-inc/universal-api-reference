# Geotab: List Fill-Ups

Lists Geotab-detected refueling events for a device and date range, including fuel volume when available.

```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-fill-ups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-fill-ups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "b123",
    "fromDate": "2026-11-01T00:00:00Z",
    "toDate": "2026-12-01T00:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-fill-ups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "b123",
      "fromDate": "2026-11-01T00:00:00Z",
      "toDate": "2026-12-01T00:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | Example: `b123`. |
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
      "confidence": "string",
      "cost": 1,
      "currencyCode": "string",
      "dateTime": "string",
      "derivedVolume": 1,
      "device": {
        "id": "string"
      },
      "distance": 1,
      "driver": "string",
      "id": "string",
      "location": {
        "x": 1,
        "y": 1
      },
      "odometer": 1,
      "productType": "string",
      "tankCapacity": {
        "source": "string",
        "volume": 1
      },
      "tankLevelExtrema": {
        "maximaPoint": {
          "data": 1,
          "dateTime": "string",
          "source": "string"
        },
        "minimaPoint": {
          "data": 1,
          "dateTime": "string",
          "source": "string"
        }
      },
      "totalFuelUsed": 1,
      "version": "string",
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `confidence` | string |  |
| `cost` | number |  |
| `currencyCode` | string |  |
| `dateTime` | string |  |
| `derivedVolume` | number |  |
| `device.id` | string |  |
| `distance` | number |  |
| `driver` | string |  |
| `id` | string |  |
| `location.x` | number |  |
| `location.y` | number |  |
| `odometer` | number |  |
| `productType` | string |  |
| `tankCapacity.source` | string |  |
| `tankCapacity.volume` | number |  |
| `tankLevelExtrema.maximaPoint.data` | number |  |
| `tankLevelExtrema.maximaPoint.dateTime` | string |  |
| `tankLevelExtrema.maximaPoint.source` | string |  |
| `tankLevelExtrema.minimaPoint.data` | number |  |
| `tankLevelExtrema.minimaPoint.dateTime` | string |  |
| `tankLevelExtrema.minimaPoint.source` | string |  |
| `totalFuelUsed` | number |  |
| `version` | string |  |
| `volume` | number |  |

## Native endpoint

Through the native Geotab API, this operation is `POST /` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-fill-ups.md) for the provider-specific parameters and requirements.

