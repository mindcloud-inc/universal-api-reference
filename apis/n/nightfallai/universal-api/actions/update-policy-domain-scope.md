# Nightfall.ai: Update Policy Domain Scope

Updates a policy domain scope in Nightfall.ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/update-policy-domain-scope/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nightfall.ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/update-policy-domain-scope/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "policyID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nightfallai/actions/update-policy-domain-scope/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "policyID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `policyID` | string | yes | The policy UUID to update. |
| `add` | object | no | Object containing domains to add to policy scope. |
| `delete` | object | no | Object containing domains to remove from policy scope. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Nightfall.ai API returns.

## Native endpoint

Through the native Nightfall.ai API, this operation is `POST /policy/v1/:policyID/scope/domains` (base URL `https://api.nightfall.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-policy-domain-scope.md) for the provider-specific parameters and requirements.

