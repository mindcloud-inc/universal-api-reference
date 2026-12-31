# Create Lead with Acumatica

## Endpoint

- **Method:** `PUT`
- **Path:** `/entity/{endpointName}/{endpointVersion}/Lead`
- **Base URL:** `{uRL}`
- **Official documentation:** [Create Lead](https://beacon.acumatica.com/r/Integration-Development-Guide/REST-API-Examples/Lead/Create-a-Lead)

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Accept` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `FirstName` | body | `object` | no | — |
| `FirstName.value` | body | `string` | no | — |
| `LastName` | body | `object` | no | — |
| `LastName.value` | body | `string` | no | — |
| `Email` | body | `object` | no | — |
| `Email.value` | body | `string` | no | — |
| `CompanyName` | body | `object` | no | — |
| `CompanyName.value` | body | `string` | no | — |
| `LeadClass` | body | `object` | no | — |
| `LeadClass.value` | body | `string` | no | Enter a lead class ID configured in Acumatica. |
| `Owner` | body | `object` | no | — |
| `Owner.value` | body | `string` | no | Enter the Acumatica user ID. If you specify a workgroup, the owner must belong to it. |
| `Address` | body | `object` | no | — |
| `Address.AddressLine1` | body | `object` | no | — |
| `Address.AddressLine1.value` | body | `string` | no | — |
| `Address.AddressLine2` | body | `object` | no | — |
| `Address.AddressLine2.value` | body | `string` | no | — |
| `Address.City` | body | `object` | no | — |
| `Address.City.value` | body | `string` | no | — |
| `Address.State` | body | `object` | no | — |
| `Address.State.value` | body | `string` | no | Use the state or province code for the selected country. |
| `Address.PostalCode` | body | `object` | no | — |
| `Address.PostalCode.value` | body | `string` | no | — |
| `Address.Country` | body | `object` | no | — |
| `Address.Country.value` | body | `string` | no | Use the two-letter country code. |
| `Phone1` | body | `object` | no | — |
| `Phone1.value` | body | `string` | no | — |
| `JobTitle` | body | `object` | no | — |
| `JobTitle.value` | body | `string` | no | — |
| `WebSite` | body | `object` | no | — |
| `WebSite.value` | body | `string` | no | — |
| `Source` | body | `object` | no | — |
| `Source.value` | body | `list<string>` | no | Accepted values: `Campaign`, `Organic Search`, `Other`, `Phone Inquiry`, `Purchased List`, `Referral`, `Web`. |
| `Description` | body | `object` | no | — |
| `Description.value` | body | `string` | no | — |
| `Phone2` | body | `object` | no | — |
| `Phone2.value` | body | `string` | no | — |
| `Title` | body | `object` | no | — |
| `Title.value` | body | `string` | no | — |
| `Workgroup` | body | `object` | no | — |
| `Workgroup.value` | body | `string` | no | Enter the workgroup name as shown in Acumatica. |
| `ContactMethod` | body | `object` | no | — |
| `ContactMethod.value` | body | `list<string>` | no | Accepted values: `Any`, `Email`, `Fax`, `Mail`, `Phone`. |
| `DoNotEmail` | body | `object` | no | — |
| `DoNotEmail.value` | body | `boolean` | no | — |
| `DoNotCall` | body | `object` | no | — |
| `DoNotCall.value` | body | `boolean` | no | — |
