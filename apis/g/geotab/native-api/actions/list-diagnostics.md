# List Diagnostics with Geotab

Lists diagnostic definitions by name so you can find diagnostic IDs for measurements such as odometer, engine hours, and total idle hours.

## Endpoint

- **Method:** `POST`
- **Path:** `/`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [List Diagnostics](https://developers.geotab.com/myGeotab/apiReference/objects/Diagnostic/)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `search.name` | body | `string` | no |
| `resultsLimit` | body | `number` | no |
