# Explodely Universal API Examples

These examples use the MindCloud API key and Explodely connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Add Affiliate To Affiliate Referral Contract

Updates an affiliate referral contract in Explodely by adding an affiliate.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/explodely/actions/add-affiliate-to-affiliate-referral-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contractId": "12345",
    "affiliateUsername": "affiliate_username"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/explodely/actions/add-affiliate-to-affiliate-referral-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contractId": "12345",
      "affiliateUsername": "affiliate_username"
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
      "added": "string",
      "error": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Affiliate To Affiliate Referral Contract action reference](actions/add-affiliate-to-affiliate-referral-contract.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/explodely/latest/actions/add-affiliate-to-affiliate-referral-contract).
