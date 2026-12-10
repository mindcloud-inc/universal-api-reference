# Create Staging Order with Tecsys

## Endpoint

- **Method:** `POST`
- **Path:** `/itopia/ws/DmsWebService`
- **Base URL:** `https://prosol-test.npr.app.tecsys.cloud:443`

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `order` | body | `object` | no | Tecsys DmsStgOrdWebBc header with nested line and instruction records. |
