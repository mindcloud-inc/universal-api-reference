# Update Customer Contact with ServiceTitan

## Endpoint

- **Method:** `PATCH`
- **Path:** `crm/v2/tenant/{tenant}/customers/:id/contacts/:contactId`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Update Customer Contact](https://developer.servicetitan.io/api-details/#api=tenant-crm-v2&operation=Customers_UpdateContact)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `id` | path | `string` | yes | — |
| `contactId` | path | `string` | yes | ID of the customer's contact method |
| `type` | body | `string` | no | Phone, MobilePhone, Email, or Fax |
| `value` | body | `string` | no | The email, phone number, or fax number for the contact |
| `memo` | body | `string` | no | Short description about this contact, for example, “work #” or “Owner’s daughter - Kelly” |
