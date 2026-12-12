# List Exception Events with Geotab

Lists exception events by device, rule, and date range. Use the fleet’s idling rule to retrieve recorded idle intervals and durations.

## Endpoint

- **Method:** `POST`
- **Path:** `/`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [List Exception Events](https://developers.geotab.com/myGeotab/apiReference/objects/ExceptionEvent/)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `search.deviceSearch.id` | body | `string` | yes |
| `search.ruleSearch.id` | body | `string` | yes |
| `search.fromDate` | body | `date` | yes |
| `search.toDate` | body | `date` | yes |
| `resultsLimit` | body | `number` | no |
