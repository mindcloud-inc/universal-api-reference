# Update Location Contact with ServiceTitan

## Endpoint

- **Method:** `PATCH`
- **Path:** `crm/v2/tenant/{tenant}/locations/:id/contacts/:contactId`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Update Location Contact](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Locations_UpdateContact)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | yes | — |
| `memo` | body | `string` | no | Short description about this contact, for example, “work #” or “Owner’s daughter - Kelly” |
| `contactId` | path | `string` | yes | ID of the location's contact method |
| `type` | body | `string` | no | Phone, MobilePhone, Email, or Fax |
| `value` | body | `string` | no | The email, phone number, or fax number for the contact |
