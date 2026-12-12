# List Status Data with Geotab

Lists readings for a device and diagnostic over a date range. Geotab may interpolate readings at the date boundaries.

## Endpoint

- **Method:** `POST`
- **Path:** `/`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [List Status Data](https://developers.geotab.com/myGeotab/apiReference/objects/StatusData/)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `search.deviceSearch.id` | body | `string` | yes |
| `search.diagnosticSearch.id` | body | `string` | yes |
| `search.fromDate` | body | `date` | yes |
| `search.toDate` | body | `date` | yes |
| `resultsLimit` | body | `number` | no |
