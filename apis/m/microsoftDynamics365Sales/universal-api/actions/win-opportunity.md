# Microsoft Dynamics 365 Sales: Win Opportunity



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/win-opportunity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 Sales `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/win-opportunity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/win-opportunity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `opportunityId` | string | no | Dynamics Opportunity GUID; provide this or Aspire Opportunity ID. |
| `aspireOpportunityId` | string | no | Aspire OpportunityID as text; resolved by Dynamics alternate key grny_aspireid. Provide this or Opportunity ID. |
| `status` | number | no | Win: 3. Lose: 4 (Canceled) or 5 (Out-Sold). Default: `3`. |
| `subject` | string | no | Opportunity Close activity subject. Default: `Won`. |
| `actualEnd` | string | no | Calendar date exactly as YYYY-MM-DD; no timezone conversion. |
| `actualRevenue` | number | no | Won revenue, including zero. |
| `description` | string | no | Optional close description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "message": "string",
      "opportunityId": "string",
      "state": "string",
      "status": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | ALREADY_CLOSED when Dynamics reports the Opportunity is already closed. |
| `message` | string | Provider error message when the action fails. |
| `opportunityId` | string | Dynamics GUID or Aspire ID used to identify the Opportunity. |
| `state` | string | Won or Lost. |
| `status` | number | Dynamics status reason. |
| `success` | boolean | Whether the close action completed. |

## Native endpoint

Through the native Microsoft Dynamics 365 Sales API, this operation is `POST /WinOpportunity` (base URL `{{credentials.environmentUrl}}/api/data/v9.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/win-opportunity.md) for the provider-specific parameters and requirements.

