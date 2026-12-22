# Column Universal API Examples

These examples use the MindCloud API key and Column connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Financial Institutions



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/column/actions/list-financial-institutions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/column/actions/list-financial-institutions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "achEligible": true,
      "checkEligible": true,
      "city": "string",
      "countryCode": "string",
      "createdAt": "string",
      "fullName": "Ava Chen",
      "phoneNumber": "string",
      "realtimeEligible": true,
      "realtimeRfpEligible": true,
      "routingNumber": "string",
      "routingNumberType": "string",
      "shortName": "Ava Chen",
      "state": "string",
      "streetAddress": "string",
      "updatedAt": "string",
      "wireEligible": true,
      "wireSettlementOnly": true,
      "zipCode": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Financial Institutions action reference](actions/list-financial-institutions.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/column/latest/actions/list-financial-institutions).

## Cancel ACH Transfer



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/column/actions/cancel-ach-transfer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "achTransferId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/column/actions/cancel-ach-transfer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "achTransferId": "string"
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

See the full [Cancel ACH Transfer action reference](actions/cancel-ach-transfer.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/column/latest/actions/cancel-ach-transfer).
