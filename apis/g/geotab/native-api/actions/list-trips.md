# List Trips with Geotab

Lists trips by device and date range, including distance in kilometers and Geotab trip idling duration.

## Endpoint

- **Method:** `POST`
- **Path:** `/`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [List Trips](https://developers.geotab.com/myGeotab/apiReference/objects/Trip/)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `search.deviceSearch.id` | body | `string` | yes |
| `search.fromDate` | body | `date` | yes |
| `search.toDate` | body | `date` | yes |
| `resultsLimit` | body | `number` | no |
