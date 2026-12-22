# DocuPipe Universal API Examples

These examples use the MindCloud API key and DocuPipe connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Information

Retrieves account information from DocuPipe.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/get-account-information/run', {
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
      "awsContractDetails": {},
      "billingMethod": "string",
      "overageCredits": 1,
      "overageEnabled": true,
      "planCosts": {},
      "planName": "Ava Chen",
      "remainingCredits": 1,
      "renewalDate": "2026-05-07T12:00:00.000Z",
      "retentionDays": 1,
      "upcomingInvoice": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Account Information action reference](actions/get-account-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/docuPipe/latest/actions/get-account-information).

## Add a Class

Creates a class in DocuPipe.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/add-a-class/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "className": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/add-a-class/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "className": "Ava Chen"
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
      "classId": "string",
      "className": "Ava Chen",
      "description": "string",
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add a Class action reference](actions/add-a-class.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/docuPipe/latest/actions/add-a-class).
