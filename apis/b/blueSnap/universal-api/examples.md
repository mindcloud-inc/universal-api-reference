# BlueSnap Universal API Examples

These examples use the MindCloud API key and BlueSnap connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Plans

Retrieves plans from BlueSnap.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/list-plans/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/list-plans/run', {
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
      "lastPage": true,
      "plans": [
        {
          "chargeFrequency": "string",
          "currency": "string",
          "name": "Ava Chen",
          "planId": 1,
          "recurringChargeAmount": 1,
          "status": "string"
        }
      ],
      "totalResults": 1
    }
  ],
  "meta": {}
}
```

See the full [List Plans action reference](actions/list-plans.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blueSnap/latest/actions/list-plans).

## Capture Authorized Transaction

Captures an authorized BlueSnap transaction.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/capture-authorized-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionId": "string",
    "amount": "string",
    "currency": "string",
    "cardTransactionType": "CAPTURE"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/capture-authorized-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionId": "string",
      "amount": "string",
      "currency": "string",
      "cardTransactionType": "CAPTURE"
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
      "amount": 1,
      "cardTransactionType": "string",
      "currency": "string",
      "openToCapture": 1,
      "processingInfo": {
        "processingStatus": "string"
      },
      "transactionId": "string",
      "vaultedShopperId": 1
    }
  ],
  "meta": {}
}
```

See the full [Capture Authorized Transaction action reference](actions/capture-authorized-transaction.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/blueSnap/latest/actions/capture-authorized-transaction).
