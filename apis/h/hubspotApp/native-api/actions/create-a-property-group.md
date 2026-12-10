# Create a Property Group with HubSpot

Create and return a copy of a new property group.

## Endpoint

- **Method:** `POST`
- **Path:** `crm/properties/2026-09/:objectType/groups`
- **Base URL:** `https://api.hubapi.com`
- **API:** REST - Query Pagination
- **Official documentation:** [Create a Property Group](https://developers.hubspot.com/docs/api-reference/latest/crm/properties/property-groups/create-property)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `objectType` | path | `string` | yes | The type of object for which the property group is being created, such as contacts, companies, or deals. |
| `label` | body | `string` | yes | A human-readable label that will be shown in HubSpot. |
| `name` | body | `string` | yes | The internal property group name, which must be used when referencing the property group via the API. |
| `displayOrder` | body | `number` | no | Property groups are displayed in order starting with the lowest positive integer value. Values of -1 will cause the property group to be displayed after any positive values. |
