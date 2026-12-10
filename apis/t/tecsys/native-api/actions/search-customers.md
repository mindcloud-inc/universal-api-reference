# Search Customers with Tecsys

## Endpoint

- **Method:** `POST`
- **Path:** `/itopia/ws/DmsWebService`
- **Base URL:** `https://prosol-test.npr.app.tecsys.cloud:443`

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `customer` | body | `string` | yes | Tecsys customer number to look up. |
| `maxRows` | body | `number` | no | Maximum number of matching customer records to return. |
