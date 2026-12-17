# Create or Update Customer with Acumatica

## Endpoint

- **Method:** `PUT`
- **Path:** `/entity/{endpointName}/{endpointVersion}/Customer`
- **Base URL:** `{uRL}`
- **Official documentation:** [Create or Update Customer](https://help.acumatica.com/Wiki/ShowWiki.aspx?PageID=91dda8ed-5e92-48a5-a176-9a255506d0d6&wikiname=HelpRoot_Dev_Integration)

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Accept` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `CustomerID` | body | `object` | no | — |
| `MainContact.DisplayName` | body | `object` | no | — |
| `MainContact.Phone2.value` | body | `string` | no | — |
| `MainContact.Phone2Type.value` | body | `string` | no | — |
| `CustomerID.value` | body | `string` | no | Unique Acumatica customer identifier. Required if updating an existing customer. Leave blank to create a new customer. |
| `CustomerName` | body | `object` | no | — |
| `MainContact.Email` | body | `object` | no | — |
| `CustomerClass` | body | `object` | no | — |
| `MainContact.Phone1` | body | `object` | no | — |
| `CustomerName.value` | body | `string` | yes | — |
| `MainContact.Phone1Type` | body | `object` | no | — |
| `Status` | body | `object` | no | — |
| `AccountRef` | body | `object` | no | — |
| `MainContact.Phone2` | body | `object` | no | — |
| `CustomerClass.value` | body | `string` | no | — |
| `MainContact` | body | `object` | no | — |
| `MainContact.Phone2Type` | body | `object` | no | — |
| `MainContact.value` | body | `object` | no | — |
| `RestrictVisibilityTo` | body | `object` | no | — |
| `MainContact.Address` | body | `object` | no | — |
| `Status.value` | body | `string` | no | — |
| `AccountRef.value` | body | `string` | no | — |
| `RestrictVisibilityTo.value` | body | `string` | no | Enter the ID of a Branch, Company or Company Group to restrict visibility to that entity.  This setting is not enabled by default. To enable it: - Go to Enable/Disable Features (CS100000) - Under Standard Financials (or Multibranch Support), check whether Customer and Vendor Visibility Restriction is enabled. |
| `MainContact.DisplayName.value` | body | `string` | no | — |
| `MainContact.Email.value` | body | `string` | no | — |
| `MainContact.Phone1.value` | body | `string` | no | — |
| `MainContact.Phone1Type.value` | body | `string` | no | — |
| `MainContact.value.value` | body | `string` | no | — |
| `MainContact.Address.AddressLine1` | body | `object` | no | — |
| `MainContact.Address.AddressLine1.value` | body | `string` | no | — |
| `MainContact.Address.AddressLine2` | body | `object` | no | — |
| `MainContact.Address.AddressLine2.value` | body | `string` | no | — |
| `MainContact.Address.City` | body | `object` | no | — |
| `MainContact.Address.City.value` | body | `string` | no | — |
| `MainContact.Address.State` | body | `object` | no | — |
| `MainContact.Address.State.value` | body | `string` | no | — |
| `MainContact.Address.PostalCode` | body | `object` | no | — |
| `MainContact.Address.PostalCode.value` | body | `string` | no | — |
| `MainContact.Address.Country` | body | `object` | no | — |
| `MainContact.Address.Country.value` | body | `string` | no | — |
