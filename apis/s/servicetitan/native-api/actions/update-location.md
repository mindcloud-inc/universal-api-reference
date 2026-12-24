# Update Location with ServiceTitan

## Endpoint

- **Method:** `PATCH`
- **Path:** `crm/v2/tenant/{tenant}/locations/:id`
- **Base URL:** `https://{baseUrl}/`
- **Official documentation:** [Update Location](https://developer.servicetitan.io/docs/apis/tenant-crm/endpoints/Locations_Update)

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `address.street` | body | `string` | yes | — |
| `customFields[].typeId` | body | `list<number>` | yes | — |
| `externalData.externalData[].key` | body | `string` | yes | — |
| `externalData.patchMode` | body | `list<string>` | no | Replace is the default and removes omitted keys. Merge keeps omitted keys and deletes keys sent with a null value. Accepted values: `Merge`, `Replace`. |
| `id` | path | `list<number>` | yes | The ServiceTitan location to update. |
| `address.unit` | body | `string` | yes | — |
| `customerId` | body | `list<number>` | no | — |
| `customFields[].value` | body | `string` | yes | — |
| `externalData.applicationGuid` | body | `string` | yes | Use the GUID of the application that owns these entries. |
| `externalData.externalData[].value` | body | `string` | no | — |
| `address.city` | body | `string` | yes | — |
| `externalData.externalData[]` | body | `array<object>` | yes | — |
| `name` | body | `string` | no | — |
| `address` | body | `object` | no | When changing the address, include street, unit, city, state, ZIP and country. |
| `address.state` | body | `string` | yes | — |
| `active` | body | `boolean` | no | Set to false to deactivate the location. |
| `address.zip` | body | `string` | yes | — |
| `address.country` | body | `string` | yes | — |
| `taxZoneId` | body | `number` | no | — |
| `address.latitude` | body | `number` | no | — |
| `customFields[]` | body | `array<object>` | no | Supply all custom fields to keep. ServiceTitan removes omitted fields from the location. |
| `address.longitude` | body | `number` | no | — |
| `tagTypeIds` | body | `list<number>` | no | Supply every tag to keep. An empty list removes all tags. Send multiple values as a array. |
| `externalData` | body | `object` | no | Include the application GUID and the list of entries together. |
| `invoiceSignaturesRequired` | body | `boolean` | no | Changing this setting also affects scheduled jobs at this location. |
