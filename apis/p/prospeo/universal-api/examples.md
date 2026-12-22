# Prospeo Universal API Examples

These examples use the MindCloud API key and Prospeo connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Bulk Enrich Companies

Retrieves enriched company data from Prospeo in bulk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/bulk-enrich-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data[]": [
      {
        "identifier": "microsoft",
        "company_website": "microsoft.com"
      }
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/prospeo/actions/bulk-enrich-companies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data[]": [{"identifier":"microsoft","company_website":"microsoft.com"}]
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
      "invalidDatapoints": [
        {}
      ],
      "matched": [
        {}
      ],
      "notMatched": [
        {}
      ],
      "totalCost": 1
    }
  ],
  "meta": {}
}
```

See the full [Bulk Enrich Companies action reference](actions/bulk-enrich-companies.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/prospeo/latest/actions/bulk-enrich-companies).
