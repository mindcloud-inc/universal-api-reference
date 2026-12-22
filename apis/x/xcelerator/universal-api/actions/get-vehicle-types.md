# Xcelerator: Get Vehicle Types



```
POST https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-vehicle-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xcelerator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-vehicle-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-vehicle-types/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accountNo": "string",
      "aveMph": 1,
      "cargoClass": 1,
      "isDefault": true,
      "maxWeight": 1,
      "packageWarning": "string",
      "pic": 1,
      "serviceableCityStateWarning": "string",
      "status": "string",
      "vehicleId": 1,
      "vehicleName": "Ava Chen",
      "weightWarning": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountNo` | string |  |
| `aveMph` | number |  |
| `cargoClass` | number |  |
| `isDefault` | boolean |  |
| `maxWeight` | number |  |
| `packageWarning` | string |  |
| `pic` | number |  |
| `serviceableCityStateWarning` | string |  |
| `status` | string |  |
| `vehicleId` | number |  |
| `vehicleName` | string |  |
| `weightWarning` | string |  |

## Native endpoint

Through the native Xcelerator API, this operation is `GET v3/VehicleType/GetVehicleTypes` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vehicle-types.md) for the provider-specific parameters and requirements.

