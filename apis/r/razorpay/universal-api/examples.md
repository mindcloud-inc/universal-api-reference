# Razorpay Universal API Examples

These examples use the MindCloud API key and Razorpay connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Dispute

Retrieves a dispute from Razorpay by ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/get-dispute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/get-dispute/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "accessActivityLog": [
        "string"
      ],
      "amount": 1,
      "amountDeducted": 1,
      "billingProof": [
        "string"
      ],
      "cancellationProof": [
        "string"
      ],
      "createdAt": 1,
      "currency": "string",
      "customerCommunication": [
        "string"
      ],
      "documentIds": [
        "string"
      ],
      "entity": "string",
      "explanationLetter": [
        "string"
      ],
      "id": "string",
      "paymentId": "string",
      "phase": "string",
      "proofOfService": [
        "string"
      ],
      "reasonCode": "string",
      "reasonDescription": "string",
      "refundCancellationPolicy": [
        "string"
      ],
      "refundConfirmation": [
        "string"
      ],
      "respondBy": 1,
      "shippingProof": [
        "string"
      ],
      "status": "string",
      "submittedAt": 1,
      "summary": "string",
      "termAndConditions": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Dispute action reference](actions/get-dispute.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/razorpay/latest/actions/get-dispute).

## Accept Dispute

Accepts a dispute in Razorpay as lost.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/accept-dispute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/accept-dispute/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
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
      "accessActivityLog": [
        "string"
      ],
      "amount": 1,
      "amountDeducted": 1,
      "billingProof": [
        "string"
      ],
      "cancellationProof": [
        "string"
      ],
      "createdAt": 1,
      "currency": "string",
      "customerCommunication": [
        "string"
      ],
      "documentIds": [
        "string"
      ],
      "entity": "string",
      "explanationLetter": [
        "string"
      ],
      "id": "string",
      "paymentId": "string",
      "phase": "string",
      "proofOfService": [
        "string"
      ],
      "reasonCode": "string",
      "reasonDescription": "string",
      "refundCancellationPolicy": [
        "string"
      ],
      "refundConfirmation": [
        "string"
      ],
      "respondBy": 1,
      "shippingProof": [
        "string"
      ],
      "status": "string",
      "submittedAt": 1,
      "summary": "string",
      "termAndConditions": [
        "string"
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Accept Dispute action reference](actions/accept-dispute.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/razorpay/latest/actions/accept-dispute).
