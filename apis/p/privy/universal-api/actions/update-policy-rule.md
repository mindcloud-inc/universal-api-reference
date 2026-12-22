# Privy: Update Policy Rule

Updates a rule in a Privy policy.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/update-policy-rule/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/update-policy-rule/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policyId": "string",
    "ruleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/update-policy-rule/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policyId": "string",
      "ruleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `policyId` | string | yes | Privy policy ID. |
| `ruleId` | string | yes | Privy policy rule ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "conditions": [
        {
          "field": "string",
          "field_source": "string",
          "operator": "string",
          "value": "string"
        }
      ],
      "id": "string",
      "method": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `conditions[].field` | string |  |
| `conditions[].field_source` | string |  |
| `conditions[].operator` | string |  |
| `conditions[].value` | string |  |
| `id` | string |  |
| `method` | string |  |
| `name` | string |  |

## Native endpoint

Through the native Privy API, this operation is `PATCH /v1/policies/{{policyId}}/rules/{{ruleId}}` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-policy-rule.md) for the provider-specific parameters and requirements.

