# Create Asset Group with Geotab

## Endpoint

- **Method:** `POST`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [Create Asset Group](https://developers.geotab.com/myGeotab/apiReference/methods/Add/)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `entity` | body | `object` | yes | MyGeotab Group payload. Provide the group name and the parent group as `parent: { id: "<parent group ID>" }`. |
