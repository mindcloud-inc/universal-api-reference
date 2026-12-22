# OneSuite: Connect Opportunity to Company

Connects an opportunity to a company in OneSuite.

```
POST https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/connect-opportunity-to-company/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OneSuite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/connect-opportunity-to-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "opportunityId": "cmo7h1vjm02stbo05mhgr2rmy",
    "companyId": "cmo7gzxna02smbo056u59sb9y"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/connect-opportunity-to-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "opportunityId": "cmo7h1vjm02stbo05mhgr2rmy",
      "companyId": "cmo7gzxna02smbo056u59sb9y"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `opportunityId` | string | yes | Opportunity ID from the connect-opportunity-company docs. Example: `cmo7h1vjm02stbo05mhgr2rmy`. |
| `companyId` | string | yes | Company ID to connect to the opportunity. Example: `cmo7gzxna02smbo056u59sb9y`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native OneSuite API returns.

## Native endpoint

Through the native OneSuite API, this operation is `POST /v1/opportunities/:opportunity_id/company` (base URL `https://api.onesuite.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/connect-opportunity-to-company.md) for the provider-specific parameters and requirements.

