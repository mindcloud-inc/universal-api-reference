# List Rules with Geotab

Lists MyGeotab rules. Search by name to find the ID of a rule, such as the fleet’s idling rule.

## Endpoint

- **Method:** `POST`
- **Path:** `/`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [List Rules](https://developers.geotab.com/myGeotab/apiReference/objects/Rule/)

## Parameters

| Parameter | Location | Type | Required |
| --- | --- | --- | --- |
| `search.name` | body | `string` | no |
| `resultsLimit` | body | `number` | no |
