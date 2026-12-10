# List Property Groups with HubSpot

Read all existing property groups for the specified object type and HubSpot account.

## Endpoint

- **Method:** `GET`
- **Path:** `crm/properties/2026-09/:objectType/groups`
- **Base URL:** `https://api.hubapi.com`
- **API:** REST - Query Pagination
- **Official documentation:** [List Property Groups](https://developers.hubspot.com/docs/api-reference/latest/crm/properties/property-groups/get-properties)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `locale` | query | `string` | no | The language locale to use for property group labels. This can help in displaying labels in the preferred language. |
| `objectType` | path | `string` | yes | The type of CRM object for which to retrieve property groups, such as 'contacts' or 'deals'. |
