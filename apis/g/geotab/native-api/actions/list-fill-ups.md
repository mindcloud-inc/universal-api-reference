# List Fill-Ups with Geotab

Lists Geotab-detected refueling events for a device and date range, including fuel volume when available.

## Endpoint

- **Method:** `POST`
- **Path:** `/`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [List Fill-Ups](https://developers.geotab.com/myGeotab/apiReference/objects/FillUp/)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `search.deviceSearch.id` | body | `string` | yes |
| `search.fromDate` | body | `date` | yes |
| `search.toDate` | body | `date` | yes |
| `resultsLimit` | body | `number` | no |
