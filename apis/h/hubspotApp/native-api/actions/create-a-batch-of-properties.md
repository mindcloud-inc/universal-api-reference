# Batch Create Properties with HubSpot

Create a batch of properties using the same rules as when creating an individual property.

## Endpoint

- **Method:** `POST`
- **Path:** `crm/properties/2026-09/:objectType/batch/create`
- **Base URL:** `https://api.hubapi.com`
- **API:** REST - Query Pagination
- **Official documentation:** [Batch Create Properties](https://developers.hubspot.com/docs/api-reference/latest/crm/properties/batch/create-properties)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `objectType` | path | `string` | yes | The type of CRM object for which the properties are being created, such as contacts, companies, or deals. |
| `inputs[].fieldType` | body | `list<string>` | no | *required* Controls how the property appears in HubSpot.  Available options: booleancheckbox, calculation_equation, checkbox, date, file, html, number, phonenumber, radio, select, text, textarea |
| `inputs[].options[].displayOrder` | body | `number` | no | Options are shown in order starting with the lowest positive integer value. Values of -1 will cause the option to be displayed after any positive values. |
| `inputs[]` | body | `array<object>` | no | *required* An array of `PropertyCreate` objects, each representing a property to be created. This field is required. |
| `inputs[].groupName` | body | `list<string>` | no | *required* The name of the property group the property belongs to. |
| `inputs[].options[].hidden` | body | `boolean` | no | Hidden options won't be shown in HubSpot. |
| `inputs[].label` | body | `string` | no | A human-readable property label that will be shown in HubSpot. |
| `inputs[].options[].label` | body | `string` | no | A human-readable option label that will be shown in HubSpot. |
| `inputs[].name` | body | `string` | no | *required* The internal property name, which must be used when referencing the property via the API. |
| `inputs[].options[].value` | body | `string` | no | The internal value of the option, which must be used when setting the property value through the API. |
| `inputs[].options[].description` | body | `string` | no | (optional) A description of the option. |
| `inputs[].type` | body | `list<string>` | no | *required* The data type of the property.  Available options: bool, date, datetime, enumeration, number, phone_number, string |
| `inputs[].calculationFormula` | body | `string` | no | Represents a formula that is used to compute a calculated property. |
| `inputs[].currencyPropertyName` | body | `string` | no | A string representing the name of the currency property. |
| `inputs[].dataSensitivity` | body | `list<string>` | no | Indicates the sensitivity level of the property, with options: highly_sensitive, non_sensitive, or sensitive. |
| `inputs[].description` | body | `string` | no | A description of the property that will be shown as help text in HubSpot. |
| `inputs[].displayOrder` | body | `number` | no | Properties are displayed in order starting with the lowest positive integer value. Values of -1 will cause the property to be displayed after any positive values. |
| `inputs[].externalOptions` | body | `boolean` | no | Applicable only for 'enumeration' type properties.  Should be set to `true` in conjunction with a 'referencedObjectType' of `OWNER`.  Otherwise `false`. |
| `inputs[].formField` | body | `boolean` | no | Whether or not the property can be used in a HubSpot form. |
| `inputs[].hasUniqueValue` | body | `boolean` | no | Whether or not the property's value must be unique. Once set, this can't be changed. |
| `inputs[].hidden` | body | `boolean` | no | If `true`, the property won't be visible and can't be used in HubSpot. |
| `inputs[].numberDisplayHint` | body | `list<string>` | no | A string providing a hint on how to display numbers.  Valid values include: 'unformatted', 'formatted', 'currency', 'percentage', 'duration', 'probability'. |
| `inputs[].options[]` | body | `array` | no | A list of valid options for the property. This field is required for enumerated properties. |
| `inputs[].referencedObjectType` | body | `string` | no | Should be set to 'OWNER' when 'externalOptions' is `true`, which causes the property to dynamically pull option values from the current HubSpot users. |
| `inputs[].showCurrencySymbol` | body | `boolean` | no | A boolean indicating whether to show the currency symbol for currency fields. |
| `inputs[].textDisplayHint` | body | `list<string>` | no | A string providing a hint on how to display text.  Valid values include 'unformatted_single_line', 'multi_line', 'email', 'phone_number', 'domain_name', 'ip_address', 'physical_address', 'postal_code'. |
