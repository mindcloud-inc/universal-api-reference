# Coast: Get All Vehicles



```
POST https://connect.mindcloud.co/v2/universal/apps/coast/actions/getvehicles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Coast `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coast/actions/getvehicles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coast/actions/getvehicles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `nextPageToken` | string | no | A token that represents the next page of results. Use the token returned by a previous response to retrieve the next page of vehicles. |
| `pageSize` | number | no | The maximum number of vehicles to return per page. |
| `active` | boolean | no | Only return vehicles with this active status. |
| `departmentId` | string | no | Only return vehicles assigned to this Coast department ID. |
| `locationId` | string | no | Only return vehicles assigned to this Coast location ID. |
| `policyId` | string | no | Only return vehicles assigned to this Coast policy ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "active": true,
      "createdTime": "string",
      "departmentDetails": {},
      "departmentId": {},
      "fuelType": "string",
      "id": "string",
      "largeTankMaxAuthAmount": {},
      "licensePlate": "string",
      "licensePlateState": "string",
      "locationDetails": {},
      "locationId": {},
      "make": "string",
      "model": "string",
      "modelYear": 1,
      "name": "Ava Chen",
      "policyDetails": {},
      "policyId": {},
      "source": {
        "id": "string",
        "type": "string"
      },
      "tankCapacity": {},
      "updatedTime": "string",
      "vin": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `active` | boolean |  |
| `createdTime` | string |  |
| `departmentDetails` | object |  |
| `departmentId` | object |  |
| `fuelType` | string |  |
| `id` | string |  |
| `largeTankMaxAuthAmount` | object |  |
| `licensePlate` | string |  |
| `licensePlateState` | string |  |
| `locationDetails` | object |  |
| `locationId` | object |  |
| `make` | string |  |
| `model` | string |  |
| `modelYear` | number |  |
| `name` | string |  |
| `policyDetails` | object |  |
| `policyId` | object |  |
| `source.id` | string |  |
| `source.type` | string |  |
| `tankCapacity` | object |  |
| `updatedTime` | string |  |
| `vin` | string |  |

## Native endpoint

Through the native Coast API, this operation is `GET /v2/vehicles` (base URL `https://public.coastpay.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/getvehicles.md) for the provider-specific parameters and requirements.

