# Byteplant Email Validator Universal API Examples

These examples use the MindCloud API key and Byteplant Email Validator connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify Email Address

Retrieves email deliverability details from Byteplant Email Validator.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/verify-email-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailAddress": "name@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/verify-email-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailAddress": "name@example.com"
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
      "details": "string",
      "freemail": true,
      "info": "string",
      "ratelimitRemain": 1,
      "ratelimitSeconds": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Verify Email Address action reference](actions/verify-email-address.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/byteplantEmailValidator/latest/actions/verify-email-address).

## Create Bulk Email Validation Task

Creates a bulk email validation task in Byteplant Email Validator.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/create-bulk-email-validation-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "emailsCsv": "Email\nsupport@byteplant.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/byteplantEmailValidator/actions/create-bulk-email-validation-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "emailsCsv": "Email\nsupport@byteplant.com"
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
      "info": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Bulk Email Validation Task action reference](actions/create-bulk-email-validation-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/byteplantEmailValidator/latest/actions/create-bulk-email-validation-task).
