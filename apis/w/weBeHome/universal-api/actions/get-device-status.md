# WeBeHome: Get Device Status



```
POST https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-device-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeBeHome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-device-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "BaseUnitID": "18993"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weBeHome/actions/get-device-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "BaseUnitID": "18993"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `BaseUnitID` | string | yes | Base unit ID. Leave empty to search all accessible base units. Default: `18993`. |
| `SubUnitID` | string | no | Optional sub unit ID to return one device only. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "BUID": 1,
      "CAT": 1,
      "CD": 1,
      "DataValue": 1,
      "DESCR": "string",
      "DeviceType": "string",
      "GDESCR": "string",
      "GNO": 1,
      "LastContact": "string",
      "LastSignal": "string",
      "OperationStatus": 1,
      "ReadingUpdated": "string",
      "RSSI": 1,
      "SDESCR": "string",
      "SUID": 1,
      "Unit": "string",
      "UNO": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `BUID` | number |  |
| `CAT` | number |  |
| `CD` | number |  |
| `DataValue` | number |  |
| `DESCR` | string |  |
| `DeviceType` | string |  |
| `GDESCR` | string |  |
| `GNO` | number |  |
| `LastContact` | string |  |
| `LastSignal` | string |  |
| `OperationStatus` | number |  |
| `ReadingUpdated` | string |  |
| `RSSI` | number |  |
| `SDESCR` | string |  |
| `SUID` | number |  |
| `Unit` | string |  |
| `UNO` | number |  |

## Native endpoint

Through the native WeBeHome API, this operation is `GET WebAPI.aspx` (base URL `https://webehome.com/API`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-device-status.md) for the provider-specific parameters and requirements.

