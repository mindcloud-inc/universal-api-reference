# Razorpay: Accept Dispute

Accepts a dispute in Razorpay as lost.

```
POST https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/accept-dispute/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Razorpay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the dispute. |

## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessActivityLog` | array<string> |  |
| `amount` | number |  |
| `amountDeducted` | number |  |
| `billingProof` | array<string> |  |
| `cancellationProof` | array<string> |  |
| `createdAt` | number |  |
| `currency` | string |  |
| `customerCommunication` | array<string> |  |
| `documentIds` | array<string> |  |
| `entity` | string |  |
| `explanationLetter` | array<string> |  |
| `id` | string |  |
| `paymentId` | string |  |
| `phase` | string |  |
| `proofOfService` | array<string> |  |
| `reasonCode` | string |  |
| `reasonDescription` | string |  |
| `refundCancellationPolicy` | array<string> |  |
| `refundConfirmation` | array<string> |  |
| `respondBy` | number |  |
| `shippingProof` | array<string> |  |
| `status` | string |  |
| `submittedAt` | number |  |
| `summary` | string |  |
| `termAndConditions` | array<string> |  |
| `type` | string |  |

## Native endpoint

Through the native Razorpay API, this operation is `POST /v1/disputes/:id/accept` (base URL `https://api.razorpay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/accept-dispute.md) for the provider-specific parameters and requirements.

