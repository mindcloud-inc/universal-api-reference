# Xcelerator: Get Vehicle Types



```
GET https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-vehicle-types
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Xcelerator `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-vehicle-types?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/xcelerator/latest/actions/get-vehicle-types?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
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

