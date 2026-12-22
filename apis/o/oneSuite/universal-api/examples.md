# OneSuite Universal API Examples

These examples use the MindCloud API key and OneSuite connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Opportunity Stages

Retrieves opportunity stages from OneSuite.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/get-opportunity-stages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oneSuite/actions/get-opportunity-stages/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "bgColor": "string",
      "borderColor": "string",
      "businessId": "string",
      "createdAt": "string",
      "darkColor": "string",
      "fgColor": "string",
      "id": "string",
      "isDefault": true,
      "isFolded": true,
      "lightColor": "string",
      "name": "Ava Chen",
      "sortId": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Opportunity Stages action reference](actions/get-opportunity-stages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oneSuite/latest/actions/get-opportunity-stages).

## Connect Opportunity to Company

Connects an opportunity to a company in OneSuite.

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

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Connect Opportunity to Company action reference](actions/connect-opportunity-to-company.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oneSuite/latest/actions/connect-opportunity-to-company).
