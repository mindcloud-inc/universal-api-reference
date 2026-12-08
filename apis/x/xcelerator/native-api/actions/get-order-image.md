# Get Order Image with Xcelerator

Get order Image

## Endpoint

- **Method:** `GET`
- **Path:** `v4/Order/GetOrderImage`
- **Base URL:** `{baseURL}/Axis/`
- **Official documentation:** [Get Order Image](https://www.mobileoneonline.biz/Axis/swagger/ui/index#!/OrderV4/OrderV4_GetOrderImage)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `orderTrackingId` | query | `string` | yes | — |
| `imageType` | query | `list<string>` | yes | Type of the Image |
| `documentGuid` | query | `string` | no | — |
