# Create Orders with Xcelerator

## Endpoint

- **Method:** `POST`
- **Path:** `v4/Order/SubmitOrders`
- **Base URL:** `{baseURL}/Axis/`
- **Official documentation:** [Create Orders](https://xcel.taracan.com/Axis/swagger/ui/index#!/OrderV4/OrderV4_SubmitOrders)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orders[]` | body | `array` | no | — |
| `orders[].AutoNotifications[].Category` | body | `string` | no | — |
| `orders[].OrderPackageItems[].PackageId` | body | `number` | no | — |
| `orders[].OrderType` | body | `list` | no | — |
| `orders[].AccountNo` | body | `string` | yes | — |
| `orders[].AutoNotifications[].Email` | body | `string` | no | — |
| `orders[].OrderPackageItems[].Leg_PD` | body | `boolean` | no | — |
| `orders[].AutoNotifications[].Phone` | body | `string` | no | — |
| `orders[].OrderPackageItems[].Leg_RT` | body | `boolean` | no | — |
| `orders[].ServiceId` | body | `number` | yes | — |
| `orders[].AutoNotifications[].CallerId` | body | `number` | no | — |
| `orders[].OrderPackageItems[].PackageName` | body | `string` | no | — |
| `orders[].VehicleId` | body | `number` | yes | — |
| `orders[].AutoNotifications[].OnSubmittal` | body | `boolean` | no | — |
| `orders[].Caller` | body | `string` | no | — |
| `orders[].OrderPackageItems[].RefNo` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnPickup` | body | `boolean` | no | — |
| `orders[].Department` | body | `string` | no | — |
| `orders[].OrderPackageItems[].RefNo2` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnPOD` | body | `boolean` | no | — |
| `orders[].OrderPackageItems[].RefNo3` | body | `string` | no | — |
| `orders[].Phone` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnNextStopPickup` | body | `boolean` | no | — |
| `orders[].Email` | body | `string` | no | — |
| `orders[].OrderPackageItems[].RefNo4` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnNextStopDelivery` | body | `boolean` | no | — |
| `orders[].OrderPackageItems[].MasterPackageRefNo` | body | `string` | no | — |
| `orders[].SpecInstr` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnDriverAssigned` | body | `boolean` | no | — |
| `orders[].OrderPackageItems[].weight` | body | `string` | no | — |
| `orders[].RoundTrip` | body | `boolean` | no | — |
| `orders[].AutoNotifications[].OnPickupProximityReached` | body | `boolean` | no | — |
| `orders[].ClientRefNo` | body | `string` | no | — |
| `orders[].OrderPackageItems[].length` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnDeliveryProximityReached` | body | `boolean` | no | — |
| `orders[].ClientRefNo2` | body | `string` | no | — |
| `orders[].OrderPackageItems[].width` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnPickupEtaChange` | body | `boolean` | no | — |
| `orders[].ClientRefNo3` | body | `string` | no | — |
| `orders[].OrderPackageItems[].height` | body | `string` | no | — |
| `orders[].AutoNotifications[].OnDeliveryEtaChange` | body | `boolean` | no | — |
| `orders[].ClientRefNo4` | body | `string` | no | — |
| `orders[].OrderPackageItems[].nonDeliverable` | body | `string` | no | — |
| `orders[].PCoName` | body | `string` | no | — |
| `orders[].pContact` | body | `string` | no | PContact |
| `orders[].PStreet` | body | `string` | no | — |
| `orders[].PStreet2` | body | `string` | no | — |
| `orders[].PCity` | body | `string` | no | — |
| `orders[].PState` | body | `string` | no | — |
| `orders[].PZip` | body | `string` | no | — |
| `orders[].PSpecInstr` | body | `string` | no | — |
| `orders[].DCoName` | body | `string` | no | — |
| `orders[].DContact` | body | `string` | no | — |
| `orders[].DEmail` | body | `string` | no | — |
| `orders[].DPhone` | body | `string` | no | — |
| `orders[].DStreet` | body | `string` | no | — |
| `orders[].DStreet2` | body | `string` | no | — |
| `orders[].DCity` | body | `string` | no | — |
| `orders[].DState` | body | `string` | no | — |
| `orders[].DZip` | body | `string` | no | — |
| `orders[].DSpecInstr` | body | `string` | no | — |
| `orders[].PickupTargetFrom` | body | `date` | no | — |
| `orders[].PickupTargetTo` | body | `date` | no | — |
| `orders[].DeliveryTargetFrom` | body | `date` | no | — |
| `orders[].DeliveryTargetTo` | body | `date` | no | — |
| `orders[].SchedulingStatus` | body | `list` | no | — |
| `orders[].OrderPackageItems[]` | body | `array` | no | — |
| `orders[].AutoNotifications[]` | body | `array` | no | — |
