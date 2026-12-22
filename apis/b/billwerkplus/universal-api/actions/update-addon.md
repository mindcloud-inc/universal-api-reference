# Billwerkplus: Update Add-On

Updates an add-on in Billwerkplus.

```
POST https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/update-addon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Billwerkplus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/update-addon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "handle": "string",
    "name": "Ava Chen",
    "amount": 1,
    "type": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billwerkplus/actions/update-addon/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "handle": "string",
      "name": "Ava Chen",
      "amount": 1,
      "type": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `handle` | string | yes | Add-on handle. |
| `name` | string | yes | Name of add-on. Used as order line text. |
| `amount` | number | yes | Add-on amount. |
| `type` | list | yes | Add-on type: on_off or quantity. One of: `0`, `1`. |
| `allPlans` | boolean | no | Whether all plans are eligible for this add-on. Default: `true`. |
| `amountInclVat` | boolean | no | Whether the amount already includes VAT. Default: `true`. |
| `description` | string | no | Optional description of add-on. |
| `currency` | string | no | Optional ISO 4217 currency code for the add-on. |
| `vat` | number | no | Optional VAT rate for the add-on. |
| `eligiblePlans[]` | array<string> | no | Plan handles eligible for this add-on when all plans is false. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taxPolicy` | string | no | Optional tax policy handle for the add-on. |
| `entitlements[]` | array<string> | no | Entitlement handles for the add-on. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Billwerkplus API returns.

## Native endpoint

Through the native Billwerkplus API, this operation is `PUT /add_on/:handle` (base URL `https://api.frisbii.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-addon.md) for the provider-specific parameters and requirements.

