# Voucherify: Get Validation Rule

Retrieves a validation rule from Voucherify.

```
POST https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-validation-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Voucherify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-validation-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "validationRuleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voucherify/actions/get-validation-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "validationRuleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `validationRuleId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "applicableTo": {},
      "bundleRules": {},
      "createdAt": "string",
      "id": "string",
      "name": "Ava Chen",
      "object": "string",
      "rules": {},
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `applicableTo` | object |  |
| `bundleRules` | object |  |
| `createdAt` | string |  |
| `id` | string |  |
| `name` | string |  |
| `object` | string |  |
| `rules` | object |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Voucherify API, this operation is `GET /validation-rules/:validationRuleId` (base URL `https://us1.api.voucherify.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-validation-rule.md) for the provider-specific parameters and requirements.

