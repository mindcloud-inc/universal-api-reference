# Microsoft Dynamics 365 Sales: Create Opportunity



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/create-opportunity/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 Sales `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/create-opportunity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "aspireOpportunityId": "string",
    "fields": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365Sales/actions/create-opportunity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "aspireOpportunityId": "string",
      "fields": {}
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `aspireOpportunityId` | string | yes | Aspire OpportunityID as text; stored in grny_aspireid (Text); duplicates rejected by alternate key grny_uniqueaspireid. |
| `fields` | object | yes | Required Opportunity JSON object using writable Dataverse logical column names. Include name (max 300). Use verified @odata.bind navigation properties for relationships. Omit grny_aspireid because it is in the URL; exclude statecode/statuscode and other unsupported fields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "opportunityid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `opportunityid` | string | GUID of the newly created Dynamics Opportunity returned by Prefer: return=representation with $select=opportunityid. |

## Native endpoint

Through the native Microsoft Dynamics 365 Sales API, this operation is `POST /opportunities` (base URL `{{credentials.environmentUrl}}/api/data/v9.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-opportunity.md) for the provider-specific parameters and requirements.

