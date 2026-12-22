# Create Competitor with Microsoft Dynamics 365 Sales

## Endpoint

- **Method:** `POST`
- **Path:** `/competitors`
- **Base URL:** `{environmentUrl}/api/data/v9.2`

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `competitorid` | body | `string` | no | Optional deterministic GUID sent as competitorid in the POST body. Omit to let Dataverse assign the ID. Maximum length: 36. |
| `fields` | body | `object` | yes | Required object of writable competitor column logical names and values. Include name. Do not repeat competitorid when Record ID is set. |
| `$select` | query | `string` | no | Optional comma-separated column logical names to return. Send multiple values as a string separated by `,`. |
