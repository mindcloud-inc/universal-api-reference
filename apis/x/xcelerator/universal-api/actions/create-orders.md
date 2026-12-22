# Xcelerator: Create Orders



```
POST https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/create-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xcelerator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/create-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orders[].accountNo": "string",
    "orders[].serviceId": 1,
    "orders[].vehicleId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/create-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orders[].accountNo": "string",
      "orders[].serviceId": 1,
      "orders[].vehicleId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orders[]` | array | no |  |
| `orders[].autoNotifications[].category` | string | no |  |
| `orders[].orderPackageItems[].packageId` | number | no |  |
| `orders[].orderType` | list | no |  |
| `orders[].accountNo` | string | yes |  |
| `orders[].autoNotifications[].email` | string | no |  |
| `orders[].orderPackageItems[].legPD` | boolean | no |  |
| `orders[].autoNotifications[].phone` | string | no |  |
| `orders[].orderPackageItems[].legRT` | boolean | no |  |
| `orders[].serviceId` | number | yes |  |
| `orders[].autoNotifications[].callerId` | number | no |  |
| `orders[].orderPackageItems[].packageName` | string | no |  |
| `orders[].vehicleId` | number | yes |  |
| `orders[].autoNotifications[].onSubmittal` | boolean | no |  |
| `orders[].caller` | string | no |  |
| `orders[].orderPackageItems[].referenceNo1` | string | no |  |
| `orders[].autoNotifications[].onPickup` | boolean | no |  |
| `orders[].department` | string | no |  |
| `orders[].orderPackageItems[].referenceNo2` | string | no |  |
| `orders[].autoNotifications[].onPOD` | boolean | no |  |
| `orders[].orderPackageItems[].referenceNo3` | string | no |  |
| `orders[].phone` | string | no |  |
| `orders[].autoNotifications[].onNextStopPickup` | boolean | no |  |
| `orders[].email` | string | no |  |
| `orders[].orderPackageItems[].referenceNo4` | string | no |  |
| `orders[].autoNotifications[].onNextStopDelivery` | boolean | no |  |
| `orders[].orderPackageItems[].masterPackageRefNo` | string | no |  |
| `orders[].specInstr` | string | no |  |
| `orders[].autoNotifications[].onDriverAssigned` | boolean | no |  |
| `orders[].orderPackageItems[].weight` | string | no |  |
| `orders[].roundTrip` | boolean | no |  |
| `orders[].autoNotifications[].onPickupProximityReached` | boolean | no |  |
| `orders[].clientRefNo` | string | no |  |
| `orders[].orderPackageItems[].length` | string | no |  |
| `orders[].autoNotifications[].onDeliveryProximityReached` | boolean | no |  |
| `orders[].clientRefNo2` | string | no |  |
| `orders[].orderPackageItems[].width` | string | no |  |
| `orders[].autoNotifications[].onPickupEtaChange` | boolean | no |  |
| `orders[].clientRefNo3` | string | no |  |
| `orders[].orderPackageItems[].height` | string | no |  |
| `orders[].autoNotifications[].onDeliveryEtaChange` | boolean | no |  |
| `orders[].clientRefNo4` | string | no |  |
| `orders[].orderPackageItems[].nonDeliverable` | string | no |  |
| `orders[].pcoName` | string | no |  |
| `orders[].pContact` | string | no | PContact |
| `orders[].pStreet` | string | no |  |
| `orders[].pStreet2` | string | no |  |
| `orders[].pCity` | string | no |  |
| `orders[].pState` | string | no |  |
| `orders[].pZip` | string | no |  |
| `orders[].pSpecInstr` | string | no |  |
| `orders[].dCoName` | string | no |  |
| `orders[].dContact` | string | no |  |
| `orders[].deliveryEmail` | string | no |  |
| `orders[].deliveryPhone` | string | no |  |
| `orders[].dStreet` | string | no |  |
| `orders[].dStreet2` | string | no |  |
| `orders[].dCity` | string | no |  |
| `orders[].dState` | string | no |  |
| `orders[].dZip` | string | no |  |
| `orders[].dSpecInstr` | string | no |  |
| `orders[].pickupTargetFrom` | date | no |  |
| `orders[].pickupTargetTo` | date | no |  |
| `orders[].deliveryTargetFrom` | date | no |  |
| `orders[].deliveryTargetTo` | date | no |  |
| `orders[].schedulingStatus` | list | no |  |
| `orders[].orderPackageItems[]` | array | no |  |
| `orders[].autoNotifications[]` | array | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Xcelerator API returns.

## Native endpoint

Through the native Xcelerator API, this operation is `POST v4/Order/SubmitOrders` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-orders.md) for the provider-specific parameters and requirements.

