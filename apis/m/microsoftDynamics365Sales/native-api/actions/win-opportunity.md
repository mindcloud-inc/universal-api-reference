# Win Opportunity with Microsoft Dynamics 365 Sales

## Endpoint

- **Method:** `POST`
- **Path:** `/WinOpportunity`
- **Base URL:** `{environmentUrl}/api/data/v9.2`
- **Official documentation:** [Win Opportunity](https://learn.microsoft.com/en-us/dynamics365/developer/reference/mcp-tools/close_opportunity)

## Headers

Send these additional headers for this operation:

| Header | Value |
| --- | --- |
| `Content-Type` | `application/json` |

## Parameters

| Parameter | Location | Type | Required | Description |
| --- | --- | --- | --- | --- |
| `opportunityId` | body | `string` | no | Dynamics Opportunity GUID; provide this or Aspire Opportunity ID. |
| `aspireOpportunityId` | body | `string` | no | Aspire OpportunityID as text; resolved by Dynamics alternate key grny_aspireid. Provide this or Opportunity ID. |
| `status` | body | `number` | no | Win: 3. Lose: 4 (Canceled) or 5 (Out-Sold). |
| `subject` | body | `string` | no | Opportunity Close activity subject. |
| `actualEnd` | body | `string` | no | Calendar date exactly as YYYY-MM-DD; no timezone conversion. |
| `actualRevenue` | body | `number` | no | Won revenue, including zero. |
| `description` | body | `string` | no | Optional close description. |
