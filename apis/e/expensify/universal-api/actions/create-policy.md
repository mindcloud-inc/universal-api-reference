# Expensify: Create Policy

Creates a new policy in Expensify.

```
POST https://connect.mindcloud.co/v2/universal/apps/expensify/actions/create-policy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Expensify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/expensify/actions/create-policy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policyName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/expensify/actions/create-policy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policyName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `policyName` | string | yes | The name of the policy to create. |
| `plan` | string | no | Optional policy plan. One of: `0`, `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "policyID": "string",
      "policyName": "Ava Chen",
      "responseCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `policyID` | string |  |
| `policyName` | string |  |
| `responseCode` | number |  |

## Native endpoint

Through the native Expensify API, this operation is `POST ExpensifyIntegrations` (base URL `https://integrations.expensify.com/Integration-Server/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-policy.md) for the provider-specific parameters and requirements.

