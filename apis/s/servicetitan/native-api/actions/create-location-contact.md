# Create Location Contact with ServiceTitan

## Endpoint

- **Method:** `POST`
- **Path:** `crm/v2/tenant/{tenant}/locations/:id/contacts`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Create Location Contact](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Locations_CreateContact)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | yes | — |
| `type` | body | `string` | yes | Phone, MobilePhone, Email, or Fax |
| `value` | body | `string` | yes | The email, phone number, or fax number for the contact |
| `memo` | body | `string` | no | Short description about this contact, for example, “work #” or “Owner’s daughter - Kelly” |
