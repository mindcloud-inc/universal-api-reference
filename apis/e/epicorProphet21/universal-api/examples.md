# Epicor Prophet 21 Universal API Examples

These examples use the MindCloud API key and Epicor Prophet 21 connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Product Groups



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-product-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epicorProphet21/actions/list-product-groups/run', {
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
      "adminFeeFlag": "string",
      "applyMinMarginRulesFlag": "string",
      "assetAccountNo": "string",
      "companyId": "string",
      "compressorFlag": "string",
      "cosAccountNo": "string",
      "dateCreated": "string",
      "dateLastModified": "string",
      "deleteFlag": "string",
      "enableLineProfitWarning": "string",
      "environmentalFeeFlag": "string",
      "includeInSizeAnalysisFlag": "string",
      "lastMaintainedBy": "string",
      "oeSkipProfitCheckUncosted": "string",
      "oeSkipProfitCheckUnpriced": "string",
      "priceRoundingFlag": "string",
      "productGroupDesc": "string",
      "productGroupId": "string",
      "productGroupUid": 1,
      "revenueAccountNo": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Product Groups action reference](actions/list-product-groups.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/epicorProphet21/latest/actions/list-product-groups).
