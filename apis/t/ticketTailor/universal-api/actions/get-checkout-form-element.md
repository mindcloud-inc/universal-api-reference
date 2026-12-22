# Ticket Tailor: Get Checkout Form Element

Retrieves a checkout form element from Ticket Tailor.

```
POST https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-checkout-form-element/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ticket Tailor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-checkout-form-element/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "checkoutFormId": "string",
    "checkoutFormElementId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ticketTailor/actions/get-checkout-form-element/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "checkoutFormId": "string",
      "checkoutFormElementId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `checkoutFormId` | string | yes | Ticket Tailor checkout form ID. |
| `checkoutFormElementId` | string | yes | Ticket Tailor checkout form element ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checkoutFormId": "string",
      "id": "string",
      "object": "string",
      "options": [
        "string"
      ],
      "perTicket": "string",
      "question": "string",
      "required": "string",
      "termsAndConditions": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checkoutFormId` | string | A unique identifier for the checkout form |
| `id` | string | A unique identifier for the checkout form element |
| `object` | string |  |
| `options` | array<string> | List of possible answers for the element |
| `perTicket` | string | Whether the checkout form element is asked globally or per ticket |
| `question` | string | The question to be answered |
| `required` | string | Indicates whether the question is required to answer |
| `termsAndConditions` | string | The HTML content for Terms & Conditions elements (termsCheckbox and termsSignature types only). Returns null for other element types. |
| `type` | string | The type of the checkout form element |

## Native endpoint

Through the native Ticket Tailor API, this operation is `GET /v1/checkout_forms/:checkout_form_id/elements/:checkout_form_element_id` (base URL `https://api.tickettailor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-checkout-form-element.md) for the provider-specific parameters and requirements.

