# Create Asset with Geotab

## Endpoint

- **Method:** `POST`
- **Base URL:** `https://{server}/apiv1`
- **Official documentation:** [Create Asset](https://developers.geotab.com/myGeotab/apiReference/methods/Add/)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `entity` | body | `object` | yes | MyGeotab Device payload. For an untracked asset, pass a name and explicitly set `serialNumber` to an empty string. For a tracked asset, use the Geotab device serial number. Include group IDs when assigning the asset to groups. |
