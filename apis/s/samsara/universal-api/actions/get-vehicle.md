# Samsara: Get Vehicle



```
POST https://connect.mindcloud.co/v2/universal/apps/samsara/actions/get-vehicle/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Samsara `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/samsara/actions/get-vehicle/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/samsara/actions/get-vehicle/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Samsara vehicle ID or external ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": [
        {
          "id": "string",
          "name": "Ava Chen",
          "stringValues": [
            "string"
          ]
        }
      ],
      "cameraSerial": "string",
      "externalIds": {
        "samsara": {
          "serial": "string",
          "vin": "string"
        }
      },
      "gateway": {
        "model": "string",
        "serial": "string"
      },
      "harshAccelerationSettingType": "string",
      "id": "string",
      "licensePlate": "string",
      "make": "string",
      "model": "string",
      "name": "Ava Chen",
      "notes": "string",
      "serial": "string",
      "staticAssignedDriver": {
        "id": "string",
        "name": "Ava Chen"
      },
      "tags": [
        {
          "id": "string",
          "name": "Ava Chen"
        }
      ],
      "vehicleRegulationMode": "string",
      "vin": "string",
      "year": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes[].id` | string |  |
| `attributes[].name` | string |  |
| `attributes[].stringValues` | array<string> |  |
| `cameraSerial` | string |  |
| `externalIds.samsara.serial` | string |  |
| `externalIds.samsara.vin` | string |  |
| `gateway.model` | string |  |
| `gateway.serial` | string |  |
| `harshAccelerationSettingType` | string |  |
| `id` | string |  |
| `licensePlate` | string |  |
| `make` | string |  |
| `model` | string |  |
| `name` | string |  |
| `notes` | string |  |
| `serial` | string |  |
| `staticAssignedDriver.id` | string |  |
| `staticAssignedDriver.name` | string |  |
| `tags[].id` | string |  |
| `tags[].name` | string |  |
| `vehicleRegulationMode` | string |  |
| `vin` | string |  |
| `year` | string |  |

## Native endpoint

Through the native Samsara API, this operation is `GET fleet/vehicles/:id` (base URL `https://api.samsara.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-vehicle.md) for the provider-specific parameters and requirements.

