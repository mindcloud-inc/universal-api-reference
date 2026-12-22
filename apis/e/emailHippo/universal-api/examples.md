# Email Hippo Universal API Examples

These examples use the MindCloud API key and Email Hippo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Quota Usage

Retrieves quota usage details from Email Hippo.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/get-quota-usage/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/emailHippo/actions/get-quota-usage/run', {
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
      "accountId": 1,
      "errorSummary": "string",
      "licenseKey": "string",
      "nextQuotaResetDate": "string",
      "quotaRemaining": 1,
      "quotaUsed": 1,
      "reportedDate": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Quota Usage action reference](actions/get-quota-usage.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/emailHippo/latest/actions/get-quota-usage).
