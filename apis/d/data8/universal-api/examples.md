# Data8 Universal API Examples

These examples use the MindCloud API key and Data8 connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Validate Bank Account

Validates a bank account with Data8.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-bank-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sortCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/data8/actions/validate-bank-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sortCode": "string"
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
      "AccountNumber": "string",
      "Address": {
        "RawAddress": {
          "Postcode": "string"
        }
      },
      "BICCode": "string",
      "BranchName": "Ava Chen",
      "FullBankName": "Ava Chen",
      "SortCode": "string",
      "Status": {
        "CreditsRemaining": 1,
        "ErrorMessage": "string",
        "Success": true
      },
      "Valid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Validate Bank Account action reference](actions/validate-bank-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/data8/latest/actions/validate-bank-account).
