# Better Proposals Universal API Examples

These examples use the MindCloud API key and Better Proposals connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Settings

Retrieves account settings from Better Proposals.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/get-settings/run', {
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
      "accountID": "string",
      "currencyID": "string",
      "customerJourneysActive": "string",
      "customerJourneysDefault": "string",
      "dateEdited": "2026-05-07T12:00:00.000Z",
      "editedBy": {},
      "id": "string",
      "tax": "string",
      "taxAmount": {},
      "taxLabel": {},
      "timeZone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Settings action reference](actions/get-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/betterProposals/latest/actions/get-settings).

## Create Company

Creates a company in Better Proposals.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/create-company/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/betterProposals/actions/create-company/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyName": "Ava Chen"
    }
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
      "accountID": "string",
      "companyCRMID": {},
      "companyName": "Ava Chen",
      "createdBy": "string",
      "dateCreated": "2026-05-07T12:00:00.000Z",
      "dateEdited": "2026-05-07T12:00:00.000Z",
      "deleted": "string",
      "deletedBy": {},
      "demoCompany": "string",
      "editedBy": {},
      "id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Company action reference](actions/create-company.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/betterProposals/latest/actions/create-company).
