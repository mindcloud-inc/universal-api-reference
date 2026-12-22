# Create Property Contact with Microsoft Dynamics 365 Sales

## Endpoint

- **Method:** `POST`
- **Path:** `/grny_propertycontacts`
- **Base URL:** `{environmentUrl}/api/data/v9.2`

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `grny_propertycontactid` | body | `string` | no | Optional deterministic GUID sent as grny_propertycontactid in the POST body. Omit to let Dataverse assign an ID. Maximum length: 36. |
| `fields` | body | `object` | yes | Required object of writable Dataverse column logical names and values. Use grny_propertyid@odata.bind and grny_contactid@odata.bind for lookups. Do not repeat grny_propertycontactid. |
| `$select` | query | `string` | no | Comma-separated column logical names to return. Send multiple values as a string separated by `,`. |
