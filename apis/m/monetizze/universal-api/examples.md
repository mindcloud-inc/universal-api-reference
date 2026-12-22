# Monetizze Universal API Examples

These examples use the MindCloud API key and Monetizze connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Calculate Checkout Installments

Retrieves transparent checkout installment options from Monetizze.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/calculate-checkout-installments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ctk": "string",
    "reference": "string",
    "value": 1,
    "maxInstallments": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/calculate-checkout-installments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ctk": "string",
      "reference": "string",
      "value": 1,
      "maxInstallments": 1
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
      "msg": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Calculate Checkout Installments action reference](actions/calculate-checkout-installments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/monetizze/latest/actions/calculate-checkout-installments).

## Process Transparent Checkout Order

Creates a transparent checkout order in Monetizze.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/process-transparent-checkout-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "payload": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/monetizze/actions/process-transparent-checkout-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "payload": {}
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
      "msg": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Process Transparent Checkout Order action reference](actions/process-transparent-checkout-order.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/monetizze/latest/actions/process-transparent-checkout-order).
